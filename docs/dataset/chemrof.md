# CHEMROF

The CHEMROF subset is based on the Chemical Entities Mixtures and Reactions Ontological Framework, a data model for managing information about chemical entities ranging from atoms to complex mixtures.

---

## Overview

| Property | Value |
|----------|-------|
| # Records | 111 |
| # Node Shapes | 111 |
| # Property Shapes | 1080 |
| Avg. NL Length | 197.9 words |
| Avg. Shapes per Record | 10.73 |
| Raw Records | 128 |
| Filtered Records | 17 |

---

## Domain

The shapes specify constraints on chemical entities and their relationships. Constraint patterns in this subset include:

- Closed-world restrictions via `sh:closed`
- Mandatory identifiers
- Enumerated values via `sh:in`
- Hierarchical classifications via `sh:datatype`

This subset has the highest average number of shapes per record (10.73), reflecting the complexity of chemical entity modeling.

---

## Source

The CHEMROF data source models chemical entities with aspects drawn from CHEBI, SIO, Wikipedia/Wikidata, and the NCATS Translator Chemical Working Group.

- URI: `https://w3id.org/chemrof`
- GitHub: [chemkg/chemrof](https://github.com/chemkg/chemrof)
