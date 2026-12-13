# sudoko-solver

Short description of the project.

## Project structure

```
sudoko-solver/
+-- data/
|   +-- raw/            # Original, immutable data dumps - never edit these
|   +-- interim/        # Intermediate data that has been transformed
|   +-- processed/      # Final, canonical datasets for modelling
|   \-- external/       # Data from third-party sources
+-- models/             # Trained and serialised models, predictions, summaries
+-- notebooks/          # Jupyter notebooks for exploration and communication
|   \-- 1.0-initials-description.ipynb
+-- reports/            # Generated analysis - HTML, PDF, LaTeX
|   \-- figures/        # Graphics and figures used in reporting
+-- src/                # Source code for this project
|   +-- __init__.py     # Makes src a Python module
|   +-- data/           # Scripts to download or generate data
|   +-- features/       # Scripts to turn raw data into features
|   +-- models/         # Scripts to train models and predict
|   \-- visualization/  # Exploratory and results-oriented visualisations
+-- tests/              # Unit tests for src
+-- .env                # Environment variables and API keys - gitignored
+-- .gitignore          # Files Git should ignore, e.g. data contents and .env
+-- pyproject.toml      # Project metadata and dependencies - add yourself
+-- Makefile            # Convenience commands - add yourself
\-- README.md           # This file
```

## Setup

```
python -m venv .venv
.venv\Scripts\activate
```
