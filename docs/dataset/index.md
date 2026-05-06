# Dataset Overview

The NL2SHACL dataset supports evaluation of natural language to SHACL translation across diverse domains. It comprises six subsets covering both domain-specific and general knowledge settings.

Each data point follows a unified structure consisting of a natural language description, a ground-truth shapes graph, and ontology snippets capturing the semantics of the terms referenced in the shapes graph.

<!-- Placeholder: insert example data point figure here -->
<!-- docs/images/example_datapoint.png -->

---

## Statistics

| Subset | # Records | # Node Shapes | # Prop. Shapes | Avg. NL Length | Avg. Shapes/Record |
|--------|-----------|---------------|----------------|----------------|--------------------|
| [CHEMROF](chemrof.md) | 111 | 111 | 1080 | 197.9 | 10.73 |
| [DCAT](dcat.md) | 20 | 35 | 103 | 116.2 | 6.90 |
| [ePO](epo.md) | 50 | 50 | 139 | -- | 3.78 |
| [Invoice](invoice.md) | 78 | 78 | 113 | 75.1 | 2.45 |
| [SNIK](snik.md) | 27 | 30 | 49 | -- | 2.93 |
| [DBpedia](dbpedia.md) | 10 | 10 | 11 | 9.5 | 2.10 |
| **Total** | **296** | **314** | **1495** | **138.1** | **6.11** |

---

## Filtering Summary

| Subset | # Raw Records | # Filtered Records |
|--------|---------------|-------------------|
| CHEMROF | 128 | 17 |
| DCAT | 21 | 1 |
| ePO | 378 | 235 |
| Invoice | 84 | 6 |
| SNIK | 27 | 0 |
| DBpedia | -- | -- |

Records are filtered during preprocessing due to syntactic invalidity, unresolved ontology terms, or SPARQL-based constraints. See the [Framework](../framework.md) page for details on the filtering process.

---

## Data Sources

Four subsets are selected from the [Shapes of You](https://index.shapes.of.you/) index. The Invoice subset is derived from prior work on EDIFACT-based invoice validation. The DBpedia subset is curated by the authors using the DBpedia ontology.

The subsets cover a diverse range of constraint patterns, from structural and datatype validation to semantic and logical constraints.
