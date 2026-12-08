# Animal Shelter Data Access

**Southern New Hampshire University · CS 340: Client/Server Development**

This project gives a Python notebook a reusable way to work with animal shelter records in MongoDB. The data-access class handles database operations so the notebook can focus on presenting the data.

## Design

```text
Jupyter dashboard  →  AnimalShelter class  →  PyMongo  →  MongoDB
```

| Artifact | What it shows |
| :--- | :--- |
| [AnimalShelter.py](./AnimalShelter.py) | The data-access class and its create, read, update, and delete methods. |

## Review locally

Use Python, PyMongo, Jupyter, and a local or test MongoDB instance. Import a sample CSV into the collection expected by the project and supply local-only connection settings. Use sample data and keep real credentials out of source control.

## Project status

This is a historical course project, not a deployed service. The repository documents the implementation; the notebook and database connection have not been retested with current dependencies.

[Back to the academic portfolio](https://github.com/GLIKCH/GLIKCH/blob/main/academic-portfolio.md)
