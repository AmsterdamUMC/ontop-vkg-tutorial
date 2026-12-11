---
title: "Use Case: GBIF Biodiversity Data"
---

# Use Case: GBIF Biodiversity Data

The [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/)
publishes monthly snapshots of all occurrence records as Parquet files on
Amazon S3. Using the same Ontop + DuckDB approach from the core tutorial,
you can expose these biodiversity records as a SPARQL endpoint — another
example of the VKG pattern applied to a different domain.

The full GBIF dataset contains billions of records spread across ~2800
Parquet shards. Querying it live on AWS is not practical with Ontop because
every SPARQL query would trigger a full scan of all shards. Instead, we
extract a country-level subset first, then map it with Ontop.

This chapter uses **Montserrat** (country code `MS`, 55,847 records, 4.9 MB
in the snapshot of 1 February 2025) as a quick example, and **Suriname**
(`SR`, 642,309 records, 68 MB) as a more realistic case.
The two countries were chosen because their extracts are small enough to work
with on a laptop, and because they matched related subprojects of the authors.

:::{tip}
Don't want to run the extraction yourself? Both extracts, the mapping from
this chapter and an RDF export are on Zenodo:
[10.5281/zenodo.25103374](https://doi.org/10.5281/zenodo.25103374). Download
the zip, take the Parquet files from its `data/` folder, and continue with
Step 2.
:::

---

## Prerequisites

- DuckDB installed (see [Installation](installation.md))
- Ontop CLI installed and on your PATH, with the DuckDB JDBC driver in its
  `jdbc/` folder (tested with Ontop 5.4.0 and DuckDB JDBC 1.4.4.0)
- Internet access (to download from AWS S3)

---

## Step 1 — Extract a country subset from GBIF

GBIF publishes monthly snapshots at:

```
s3://gbif-open-data-us-east-1/occurrence/YYYY-MM-01/occurrence.parquet/
```

The `extract_country.sh` script automates the extraction. It:

1. Lists all Parquet shards in the S3 bucket for a given month
2. Generates a DuckDB SQL query that scans all shards and filters by country code
3. Runs the query to produce a single local Parquet file

### The extraction script

Save this as `extract_country.sh`:

```bash
#!/bin/bash

# === Input Parameters ===
YEAR=$1
MONTH=$2
COUNTRYCODE=$3

if [ -z "$YEAR" ] || [ -z "$MONTH" ] || [ -z "$COUNTRYCODE" ]; then
  echo "Usage: ./extract_country.sh <year> <month> <country_code>"
  echo "Example: ./extract_country.sh 2025 02 SR"
  exit 1
fi

# === Zero-pad month ===
MONTH=$(printf "%02d" $MONTH)
echo "[$(date "+%Y-%m-%d %H:%M:%S")] Step 1: Listing files in S3 bucket..."

# === Step 1: List files in S3 bucket ===
S3_PATH="s3://gbif-open-data-us-east-1/occurrence/${YEAR}-${MONTH}-01/occurrence.parquet/"
FILES=$(aws s3 ls "$S3_PATH" --no-sign-request | awk '{print $4}')

if [ -z "$FILES" ]; then
  echo "!! No files found for $YEAR-$MONTH!"
  exit 1
fi
echo "[$(date "+%Y-%m-%d %H:%M:%S")]  Found files in S3."

# === Step 2: Build DuckDB SQL ===
echo "[$(date "+%Y-%m-%d %H:%M:%S")]  Step 2: Building DuckDB SQL query..."
SAFE_COUNTRYCODE=$(echo "$COUNTRYCODE" | tr ',' '_')
SQL_FILE="query_${SAFE_COUNTRYCODE}_${YEAR}_${MONTH}.sql"
PARQUET_FILE="occurrence_${SAFE_COUNTRYCODE}_${YEAR}_${MONTH}.parquet"

echo "INSTALL httpfs;" > $SQL_FILE
echo "LOAD httpfs;" >> $SQL_FILE
echo "" >> $SQL_FILE
echo "COPY (" >> $SQL_FILE
echo "  SELECT *" >> $SQL_FILE
echo "  FROM parquet_scan([" >> $SQL_FILE

for FILE in $FILES; do
  echo "    'https://gbif-open-data-us-east-1.s3.amazonaws.com/occurrence/${YEAR}-${MONTH}-01/occurrence.parquet/$FILE'," >> $SQL_FILE
done

# Remove trailing comma
sed -i '' '$ s/,$//' $SQL_FILE

echo "  ])" >> $SQL_FILE

# === Build WHERE clause ===
if [[ "$COUNTRYCODE" == *","* ]]; then
  COUNTRY_LIST=$(echo "$COUNTRYCODE" | awk -v q="'" -F',' \
    '{for (i=1; i<=NF; i++) printf q tolower($i) q (i<NF?",":"")}')
  echo "  WHERE lower(countrycode) IN (${COUNTRY_LIST})" >> $SQL_FILE
else
  echo "  WHERE lower(countrycode) = lower('${COUNTRYCODE}')" >> $SQL_FILE
fi
echo ") TO '${PARQUET_FILE}' (FORMAT PARQUET);" >> $SQL_FILE

echo "[$(date "+%Y-%m-%d %H:%M:%S")]  SQL saved to: $SQL_FILE"

# === Step 3: Run the query ===
echo "[$(date "+%Y-%m-%d %H:%M:%S")]  Step 3: Running DuckDB query..."
duckdb < $SQL_FILE
echo "[$(date "+%Y-%m-%d %H:%M:%S")] Done! File saved: $PARQUET_FILE"
```

:::{note}
This script requires the [AWS CLI](https://aws.amazon.com/cli/) to list
the S3 bucket contents. No AWS account or credentials are needed —
GBIF's bucket is public (`--no-sign-request`).

The line `sed -i '' ...` is macOS syntax. On Linux, use `sed -i ...`.
:::

:::{note}
Each snapshot folder has a `citation.txt` with the DOI to cite. For the
snapshot of 1 February 2025 this is
[10.15468/dl.vz2wug](https://doi.org/10.15468/dl.vz2wug).
:::

### Run the extraction

```bash
chmod +x extract_country.sh

# Montserrat (small, fast — good for testing)
./extract_country.sh 2025 02 MS

# Suriname (larger, more realistic)
./extract_country.sh 2025 02 SR
```

You can also extract multiple countries at once:

```bash
./extract_country.sh 2025 02 SR,GY,GF
```

:::{warning}
Extracting data scans all ~2800 Parquet shards on S3. This requires a good
internet connection and may take several minutes depending on your bandwidth.
:::

---

## Step 2 — Create the OBDA mapping

The mapping file translates DuckDB columns into RDF. It uses:

- [Darwin Core](https://dwc.tdwg.org/terms/) terms (`dwc:`) where a Darwin Core
  term exists;
- [GBIF terms](https://rs.gbif.org/terms/) (`gbif:`) for fields that only GBIF
  has, such as `gbifID`, `datasetKey`, `taxonKey`, `species` and `elevation`;
- `dcterms:license` and `dcterms:rightsHolder` for licence and rights holder;
- the Wikidata coordinate property `wdt:P625` for a WKT point.

Each occurrence gets its gbif.org page as its IRI, and dataset, publisher, taxon
and species keys link to their gbif.org pages. Numbers, dates and coordinates are
typed literals. Licences become Creative Commons IRIs.

Some columns hold lists, for example `recordedby`. Each list gets its own mapping
with `unnest()`, so every value becomes one triple.

Save this as `gbif-mapping.obda`:

```
[PrefixDeclaration]
occ:     https://www.gbif.org/occurrence/
gbifds:  https://www.gbif.org/dataset/
gbifpub: https://www.gbif.org/publisher/
gbifsp:  https://www.gbif.org/species/
ex:      http://example.org/gbif/terms/
dwc:     http://rs.tdwg.org/dwc/terms/
gbif:    http://rs.gbif.org/terms/1.0/
gbifint: http://rs.gbif.org/terms/internal/
dcterms: http://purl.org/dc/terms/
geo:     http://www.opengis.net/ont/geosparql#
wdt:     http://www.wikidata.org/prop/direct/
xsd:     http://www.w3.org/2001/XMLSchema#

[MappingDeclaration] @collection [[
mappingId   occurrence_fields
target      occ:{gbifid} a dwc:Occurrence ;
              gbif:gbifID "{gbifid}" ;
              gbif:datasetKey gbifds:{datasetkey} ;
              gbifint:publishingOrgKey gbifpub:{publishingorgkey} ;
              dwc:occurrenceID "{occurrenceid}" ;
              dwc:basisOfRecord "{basisofrecord}" ;
              dwc:occurrenceStatus "{occurrencestatus}" ;
              dwc:individualCount "{individualcount}"^^xsd:integer ;
              dwc:establishmentMeans "{establishmentmeans}" ;
              dwc:kingdom "{kingdom}" ;
              dwc:phylum "{phylum}" ;
              dwc:class "{class}" ;
              dwc:order "{order}" ;
              dwc:family "{family}" ;
              dwc:genus "{genus}" ;
              gbif:species "{species}" ;
              dwc:infraspecificEpithet "{infraspecificepithet}" ;
              dwc:taxonRank "{taxonrank}" ;
              dwc:scientificName "{scientificname}" ;
              gbif:verbatimScientificName "{verbatimscientificname}" ;
              ex:verbatimScientificNameAuthorship "{verbatimscientificnameauthorship}" ;
              gbif:taxonKey gbifsp:{taxonkey} ;
              gbif:speciesKey gbifsp:{specieskey} ;
              dwc:countryCode "{countrycode}" ;
              dwc:stateProvince "{stateprovince}" ;
              dwc:locality "{locality}" ;
              dwc:decimalLatitude "{decimallatitude}"^^xsd:double ;
              dwc:decimalLongitude "{decimallongitude}"^^xsd:double ;
              dwc:coordinateUncertaintyInMeters "{coordinateuncertaintyinmeters}"^^xsd:double ;
              dwc:coordinatePrecision "{coordinateprecision}"^^xsd:double ;
              gbif:elevation "{elevation}"^^xsd:double ;
              gbif:elevationAccuracy "{elevationaccuracy}"^^xsd:double ;
              gbif:depth "{depth}"^^xsd:double ;
              gbif:depthAccuracy "{depthaccuracy}"^^xsd:double ;
              dwc:eventDate "{eventdate}"^^xsd:dateTime ;
              dwc:day "{day}"^^xsd:integer ;
              dwc:month "{month}"^^xsd:integer ;
              dwc:year "{year}"^^xsd:integer ;
              dwc:dateIdentified "{dateidentified}"^^xsd:dateTime ;
              dwc:institutionCode "{institutioncode}" ;
              dwc:collectionCode "{collectioncode}" ;
              dwc:catalogNumber "{catalognumber}" ;
              dwc:recordNumber "{recordnumber}" ;
              dcterms:rightsHolder "{rightsholder}" ;
              gbif:lastInterpreted "{lastinterpreted}"^^xsd:dateTime .
source      SELECT gbifid, datasetkey, publishingorgkey, occurrenceid, basisofrecord,
              occurrencestatus, individualcount, establishmentmeans, kingdom, phylum,
              class, "order", family, genus, species, infraspecificepithet, taxonrank,
              scientificname, verbatimscientificname, verbatimscientificnameauthorship,
              taxonkey, specieskey, countrycode, stateprovince, locality,
              decimallatitude, decimallongitude, coordinateuncertaintyinmeters,
              coordinateprecision, elevation, elevationaccuracy, depth, depthaccuracy,
              strftime(eventdate, '%Y-%m-%dT%H:%M:%S') AS eventdate, day, month, year,
              strftime(dateidentified, '%Y-%m-%dT%H:%M:%S') AS dateidentified,
              institutioncode, collectioncode, catalognumber, recordnumber,
              rightsholder,
              strftime(lastinterpreted, '%Y-%m-%dT%H:%M:%S') AS lastinterpreted
            FROM 'occurrence_MS_2025_02.parquet'

mappingId   occurrence_license
target      occ:{gbifid} dcterms:license <{lic}> .
source      SELECT gbifid, replace(replace(replace(license, 'CC0_1_0', 'http://creativecommons.org/publicdomain/zero/1.0/legalcode'), 'CC_BY_NC_4_0', 'http://creativecommons.org/licenses/by-nc/4.0/legalcode'), 'CC_BY_4_0', 'http://creativecommons.org/licenses/by/4.0/legalcode') AS lic FROM 'occurrence_MS_2025_02.parquet' WHERE license IS NOT NULL

mappingId   occurrence_coordinates
target      occ:{gbifid} wdt:P625 "Point({decimallongitude} {decimallatitude})"^^geo:wktLiteral .
source      SELECT gbifid, decimallongitude, decimallatitude
            FROM 'occurrence_MS_2025_02.parquet'
            WHERE decimallatitude IS NOT NULL AND decimallongitude IS NOT NULL

mappingId   occurrence_recordedby
target      occ:{gbifid} dwc:recordedBy "{v}" .
source      SELECT gbifid, unnest(recordedby) AS v FROM 'occurrence_MS_2025_02.parquet'

mappingId   occurrence_identifiedby
target      occ:{gbifid} dwc:identifiedBy "{v}" .
source      SELECT gbifid, unnest(identifiedby) AS v FROM 'occurrence_MS_2025_02.parquet'

mappingId   occurrence_typestatus
target      occ:{gbifid} dwc:typeStatus "{v}" .
source      SELECT gbifid, unnest(typestatus) AS v FROM 'occurrence_MS_2025_02.parquet'

mappingId   occurrence_mediatype
target      occ:{gbifid} gbif:mediaType "{v}" .
source      SELECT gbifid, unnest(mediatype) AS v FROM 'occurrence_MS_2025_02.parquet'

mappingId   occurrence_issue
target      occ:{gbifid} gbif:issue "{v}" .
source      SELECT gbifid, unnest(issue) AS v FROM 'occurrence_MS_2025_02.parquet'
]]
```

:::{tip}
The file name `occurrence_MS_2025_02.parquet` occurs in every `FROM` clause.
To map Suriname, replace all of them, for example with
`sed 's/occurrence_MS_/occurrence_SR_/' gbif-mapping.obda > gbif-mapping-sr.obda`.
:::

:::{note}
Ontop logs `FAILED TO PARSE` for these source queries at startup, because its SQL
parser does not know DuckDB's `FROM 'file.parquet'` syntax. This is information
only: Ontop then sends the query to DuckDB as it is.
:::

---

## Step 3 — Create a minimal ontology

Save this as `gbif.ttl`:

```turtle
@prefix dwc: <http://rs.tdwg.org/dwc/terms/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .

dwc:Occurrence a owl:Class .
```

---

## Step 4 — Create the properties file

Save this as `gbif.properties`:

```properties
jdbc.driver=org.duckdb.DuckDBDriver
jdbc.url=jdbc:duckdb:
```

---

## Step 5 — Start the SPARQL endpoint

```bash
ontop endpoint \
    --ontology gbif.ttl \
    --mapping gbif-mapping.obda \
    --properties gbif.properties \
    --port=8082
```

Open: [http://localhost:8082](http://localhost:8082)

---

## Example SPARQL queries

### Count all occurrences

```sparql
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>

SELECT (COUNT(?occ) AS ?count)
WHERE {
  ?occ a dwc:Occurrence .
}
```

### List species with their taxonomic hierarchy

```sparql
PREFIX gbif: <http://rs.gbif.org/terms/1.0/>
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>

SELECT ?species ?genus ?family ?order
WHERE {
  ?occ a dwc:Occurrence ;
       gbif:species ?species ;
       dwc:genus ?genus ;
       dwc:family ?family ;
       dwc:order ?order .
}
LIMIT 20
```

### Count occurrences per institution

```sparql
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>

SELECT ?institution (COUNT(?occ) AS ?count)
WHERE {
  ?occ a dwc:Occurrence ;
       dwc:institutionCode ?institution .
}
GROUP BY ?institution
ORDER BY DESC(?count)
```

### Occurrences with coordinates (Wikidata P625)

The mapping gives coordinates with `wdt:P625` as a WKT literal, the same property
and literal type that Wikidata uses. This makes it possible to join GBIF records
with Wikidata items, or with OpenStreetMap geometries on QLever, which are also
WKT literals.

```sparql
PREFIX gbif: <http://rs.gbif.org/terms/1.0/>
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?species ?coord
WHERE {
  ?occ a dwc:Occurrence ;
       gbif:species ?species ;
       wdt:P625 ?coord .
}
LIMIT 20
```

### Count species per family

```sparql
PREFIX gbif: <http://rs.gbif.org/terms/1.0/>
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>

SELECT ?family (COUNT(DISTINCT ?species) AS ?speciesCount)
WHERE {
  ?occ a dwc:Occurrence ;
       dwc:family ?family ;
       gbif:species ?species .
}
GROUP BY ?family
ORDER BY DESC(?speciesCount)
LIMIT 20
```

---

## Can I query GBIF on AWS directly (without downloading)?

**Not practically with Ontop.** The full GBIF dataset consists of ~2800
Parquet shards totalling hundreds of gigabytes. Ontop translates each SPARQL
query into SQL, and DuckDB would need to scan all shards over the network
for every query. This makes direct S3 querying impractical for interactive
SPARQL use.

The recommended workflow is:

```
GBIF Parquet on S3 → DuckDB extract by country → local Parquet → Ontop → SPARQL
```

You **can** query GBIF's S3 Parquet files directly with DuckDB for one-off
analytical queries (using `httpfs`), but Ontop's virtual mapping approach
works best with local data where repeated SQL access is fast.

:::{tip}
For the fastest experience, a local Parquet file will always outperform a
remote S3 copy. On a laptop, the five queries above took 0.1–0.2 s on the
Montserrat extract and 0.3–1.2 s on the full Suriname extract.
:::

## Federated queries

An Ontop endpoint does not evaluate `SERVICE` clauses, so it cannot itself send
part of a query to another endpoint, such as Wikidata. It can be the *target* of a
federated query: send the query to a SPARQL engine that supports federation, and
let that engine call the Ontop endpoint with `SERVICE <http://localhost:8082/sparql>`.
GraphDB is another option: it embeds Ontop for
[virtual repositories](https://graphdb.ontotext.com/documentation/11.1/virtualization.html)
and supports federated queries.

## Towards all of GBIF

Country extracts are a proof of concept. For all of GBIF, a materialized graph
in a triple store is more suitable than a virtual one. A preview of a GBIF
SPARQL endpoint on QLever is available at <https://ui.qlever.dev/gbif>.

---

## Connection to the core tutorial

Like the OMOP use case, GBIF follows the same three-artifact VKG pattern:

| Artifact | Solar system | GBIF |
|----------|-------------|------|
| Database | PostgreSQL | DuckDB (Parquet) |
| `.properties` | `solar_system.properties` | `gbif.properties` |
| `.obda` | `solar_system.obda` | `gbif-mapping.obda` |
| `.ttl` | `solar_system.ttl` | `gbif.ttl` |

The GBIF mapping uses the [Darwin Core](https://dwc.tdwg.org/terms/) and
[GBIF](https://rs.gbif.org/terms/) vocabularies instead of a custom ontology,
demonstrating how Ontop can map to established community standards.
