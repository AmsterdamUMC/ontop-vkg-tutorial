---
title: "SPARQL Queries"
authors:
  - name: "Rowdy de Groot"
    orcid: "https://orcid.org/0000-0002-1248-1986"
---

# SPARQL Queries

The following queries can be run against the SPARQL endpoint started in
[CLI mode](cli-endpoint.md) (`http://localhost:8081/sparql`) or via
[GraphDB Desktop](graphdb-mode.md) (`http://localhost:7200/sparql`).

---

## Namespace prefixes

All queries use these prefixes:

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>
PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#>
```

---

## Query 1 — Count all persons

A basic connectivity test. If this returns a positive number, the endpoint
is working correctly.

```sparql
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT (COUNT(?p) AS ?count)
WHERE {
  ?p a omop:Person .
}
```

---

## Query 2 — List persons with gender and birth year

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>
PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#>

SELECT ?person ?genderConcept ?birthYear
WHERE {
  ?person a omop:Person .
  OPTIONAL { ?person omop:has_gender ?genderConcept . }
  OPTIONAL { ?person omop:year_of_birth ?birthYear . }
}
LIMIT 20
```

---

## Query 3 — List visits per person

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?person ?visit
WHERE {
  ?visit a omop:VisitOccurrence .
  ?person omop:has_visit_occurrence ?visit .
}
LIMIT 20
```

---

## Query 4 — List visits with visit type concept

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?person ?visit ?visitConcept
WHERE {
  ?visit a omop:VisitOccurrence .
  ?person omop:has_visit_occurrence ?visit .
  OPTIONAL { ?visit omop:has_concept ?visitConcept . }
}
LIMIT 20
```

---

## Query 5 — List conditions with concept

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?condition ?concept
WHERE {
  ?condition a omop:ConditionOccurrence .
  ?condition omop:has_concept ?concept .
}
LIMIT 20
```

---

## Query 6 — Count conditions per person

```sparql
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?person (COUNT(?condition) AS ?conditionCount)
WHERE {
  ?condition a omop:ConditionOccurrence .
  ?person omop:has_condition_occurrence ?condition .
}
GROUP BY ?person
ORDER BY DESC(?conditionCount)
LIMIT 20
```

---

## Query 7 — Drug exposures for a specific person

Replace `<http://example.org/omop/person/1>` with the IRI of the person you want to inspect. (A prefixed name such as `ex:person/1` is not valid SPARQL, because it contains a `/`.)

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?drug ?drugConcept
WHERE {
  ?drug a omop:DrugExposure .
  <http://example.org/omop/person/1> omop:has_drug_exposure ?drug .
  OPTIONAL { ?drug omop:has_concept ?drugConcept . }
}
```

---

## Query 8 — Measurements per person

```sparql
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?person ?measurement ?measurementConcept
WHERE {
  ?measurement a omop:Measurement .
  ?person omop:has_measurement ?measurement .
  OPTIONAL { ?measurement omop:has_concept ?measurementConcept . }
}
LIMIT 20
```

---

## Query 9 — All clinical facts for one person

A federated overview of all clinical data for a single patient:

```sparql
PREFIX ex:   <http://example.org/omop/>
PREFIX omop: <https://w3id.org/omop/ontology/>

SELECT ?type ?fact
WHERE {
  {
    ?fact a omop:VisitOccurrence .
    <http://example.org/omop/person/1> omop:has_visit_occurrence ?fact .
    BIND("Visit" AS ?type)
  } UNION {
    ?fact a omop:ConditionOccurrence .
    <http://example.org/omop/person/1> omop:has_condition_occurrence ?fact .
    BIND("Condition" AS ?type)
  } UNION {
    ?fact a omop:DrugExposure .
    <http://example.org/omop/person/1> omop:has_drug_exposure ?fact .
    BIND("Drug" AS ?type)
  } UNION {
    ?fact a omop:Measurement .
    <http://example.org/omop/person/1> omop:has_measurement ?fact .
    BIND("Measurement" AS ?type)
  }
}
ORDER BY ?type
```

---

## Tips

:::{tip}
- Use `LIMIT` to avoid large result sets during exploration
- The Ontop SPARQL workbench at `http://localhost:8081` has auto-completion
- SPARQL property paths (`^omop:has_drug_exposure/omop:has_gender` goes from a drug exposure to the gender of its person) can traverse multiple hops
:::
