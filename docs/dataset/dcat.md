# DCAT

The DCAT subset is based on the DCAT-AP vocabulary for describing datasets and metadata in European data portals.

---

## Overview

| Property | Value |
|----------|-------|
| # Records | 20 |
| # Node Shapes | 35 |
| # Property Shapes | 103 |
| Avg. NL Length | 116.2 words |
| Avg. Shapes per Record | 6.90 |
| Raw Records | 21 |
| Filtered Records | 1 |

---

## Domain

The shapes define constraints on metadata properties such as license, language, and publisher, often requiring values to link to controlled vocabularies. This subset notably includes nested constraints via `sh:node`, introducing multi-level validation dependencies.

Constraint patterns in this subset include:

- Metadata property constraints
- Links to controlled vocabularies
- Nested constraints via `sh:node`
- Mandatory and recommended fields

---

## Source

The DCAT-AP application profile is maintained by the Publications Office of the European Union and is widely used in European open data portals.

- Vocabulary: [DCAT-AP](https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/dcat-application-profile-data-portals-europe)
