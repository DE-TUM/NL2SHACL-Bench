# Download

All resources associated with NL2SHACL-Bench are publicly available.

---

## Dataset

The NL2SHACL dataset is available on multiple platforms:

| Platform | Link | Description |
|----------|------|-------------|
| GitHub | [DE-TUM/NL2SHACL-Bench](https://github.com/DE-TUM/NL2SHACL-Bench) | Source code and dataset files |
| HuggingFace | *(coming soon)* | Dataset in HuggingFace Datasets format |
| Zenodo | *(coming soon)* | Archived dataset with DOI |

---

## Framework

The NL2SHACL-Framework is available as part of the main repository:

[:fontawesome-brands-github: GitHub Repository](https://github.com/DE-TUM/NL2SHACL-Bench){ .md-button }

---

## Data Format

Each record in the dataset follows a unified JSON format:

```json
{
  "id": ":MandatoryAgent",
  "shacl": "@prefix : <http://data.europa.eu/r5r/> .\n...\n:MandatoryAgent a sh:NodeShape ;\n    sh:targetNode foaf:Agent ;\n    ...",
  "nl": "Every instance of foaf:Agent must exist in the dataset.",
  "ontology_snippet": {
    "http://xmlns.com/foaf/0.1/Agent": {
      "source": "local",
      "types": ["http://www.w3.org/2002/07/owl#Class"],
      "label": "Agent",
      "description": "An agent (eg. person, group, software or physical artifact)."
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Short identifier, usually the SHACL shape's prefixed name |
| `shacl` | string | A complete, self-contained Turtle document containing the shape(s) |
| `nl` | string | Natural language description of the constraint |
| `ontology_snippet` | object | Metadata for each domain/value URI referenced by the shape |

---

## License

Please refer to the [GitHub repository](https://github.com/DE-TUM/NL2SHACL-Bench) for license information.
