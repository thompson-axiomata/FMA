# Foundational Model of Anatomy (FMA) at a glance

![Foundational Model of Anatomy (FMA) overview: Anatomy](overview.svg)

Drawn from FMA 5.1.0, University of Washington. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Anatomy | Cardinal organ part (43,219), Anatomical cluster (20,594), Immaterial anatomical entity (14,015), Cardinal tissue part (5,377), Portion of tissue (4,701), Anatomical set (4,408), Organ (4,114), Developmental structure (1,811), Subdivision of cardinal body part (1,271), Cell (1,059), Cardinal cell part (971), Organ system subdivision (710) |

## Relationships on the map

- Cardinal organ part → `regional part of` → Organ
- Organ → `nerve supply` → Anatomical cluster
- Cardinal organ part → `constitutional part` → Anatomical cluster
- Anatomical set → `member` → Organ
- Cardinal organ part → `constitutional part` → Portion of tissue
- Immaterial anatomical entity → `constitutional part of` → Cardinal organ part
- Anatomical set → `member` → Anatomical cluster
- Immaterial anatomical entity → `constitutional part of` → Anatomical cluster
- Cardinal tissue part → `regional part of` → Portion of tissue

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
