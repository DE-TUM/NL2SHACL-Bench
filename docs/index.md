# NL2SHACL-Bench

**A Benchmark Suite for Natural Language to SHACL Translation**

---

!!! note "Paper"
    **NL2SHACL-Bench: A Benchmark Suite for Natural Language to SHACL Translation**
    
    Yuchen Zhou, Niels Bobet, Maribel Acosta
    
    Technical University of Munich, Munich, Germany
    
    [:fontawesome-regular-file-pdf: Paper](#){ .md-button } 
    [:fontawesome-brands-github: GitHub](https://github.com/DE-TUM/NL2SHACL-Bench){ .md-button }
    [:fontawesome-solid-database: HuggingFace](#){ .md-button }
    [:fontawesome-solid-box-archive: Zenodo](#){ .md-button }

---

## Overview

The Shapes Constraint Language (SHACL) is a W3C recommendation for validating RDF knowledge graphs. It is widely used to ensure data quality and consistency in knowledge graph-based systems. However, authoring SHACL shapes requires expertise in both the application domain and semantic web technologies, which most domain experts lack.

Translating natural language requirements into SHACL (NL2SHACL) offers a promising way to lower this barrier. Despite recent advances in large language models (LLMs), the NL2SHACL problem has not been systematically studied. No benchmark currently supports systematic evaluation of NL2SHACL generation.

**NL2SHACL-Bench** addresses these challenges. It is the first benchmark suite dedicated to natural language to SHACL translation.

---

## What is NL2SHACL-Bench?

NL2SHACL-Bench consists of three main components:

<div class="grid cards" markdown>

- :material-pipe: **NL2SHACL-Framework**

    An extensible pipeline for dataset construction and evaluation, covering the full end-to-end benchmarking workflow.

    [Learn more](framework.md)

- :material-database: **NL2SHACL-Dataset**

    319 manually verified NL-SHACL pairs across six subsets covering five domain-specific settings and one general domain (DBpedia), annotated with ontology information.

    [Learn more](dataset/index.md)

- :material-chart-bar: **NL2SHACL-Metrics**

    Six metrics across syntactic, structural, and semantic dimensions, tailored to assess the quality of translated SHACL shapes.

    [Learn more](metrics.md)

</div>

---

## Dataset at a Glance

| Subset   | # Records | # Node Shapes | # Prop. Shapes | Avg. NL Length |
|----------|-----------|---------------|----------------|----------------|
| CHEMROF  | 111       | 111           | 1080           | 197.9          |
| DCAT     | 20        | 35            | 103            | 116.2          |
| ePO      | 50        | 50            | 139            | --             |
| Invoice  | 78        | 78            | 113            | 75.1           |
| SNIK     | 27        | 30            | 49             | --             |
| DBpedia  | 10        | 10            | 11             | 9.5            |
| **Total**| **296**   | **314**       | **1495**       | **138.1**      |

---

## Key Findings

Our evaluation of four state-of-the-art LLMs shows that current models can reliably generate syntactically valid SHACL shapes, but struggle to preserve semantic correctness. This indicates that NL2SHACL-Bench is not yet saturated and provides a meaningful basis for measuring advances in the state of the art.

---

## Citation

If you use NL2SHACL-Bench in your research, please cite:

```bibtex
@inproceedings{zhou2025nl2shacl,
  title     = {NL2SHACL-Bench: A Benchmark Suite for Natural Language to SHACL Translation},
  author    = {Zhou, Yuchen and Bobet, Niels and Acosta, Maribel},
  booktitle = {Proceedings of ...},
  year      = {2025}
}
```
