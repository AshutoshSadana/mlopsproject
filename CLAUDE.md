# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Project overview

This is an **end-to-end MLOps project** that predicts student exam performance
(the **math score**) from demographic and preparation features. It follows the
classic "ML project as a Python package" layout: exploratory notebooks drive the
research, and the reusable training/inference logic lives under `src/` as
modular **components** wired together by **pipelines**.

The ML problem (see `notebook/`):

- **Goal:** regression — predict `math_score`.
- **Features:** `gender`, `race_ethnicity`, `parental_level_of_education`,
  `lunch`, `test_preparation_course` (categorical) and `reading_score`,
  `writing_score` (numerical).
- **Dataset:** `notebook/data/stud.csv` (1000 rows, no missing values, no
  duplicates).

> **Status:** This project is **early-stage / partially implemented**. Only the
> data ingestion component is complete. Several modules are intentionally empty
> stubs (see "Current implementation status" below). When asked to "continue"
> or "build the pipeline", fill these stubs in — do not assume they already work.

## Repository structure

```
.
├── notebook/
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb   # Exploratory data analysis
│   ├── 2. MODEL TRAINING.ipynb              # Model experimentation / baselines
│   └── data/stud.csv                        # Source dataset
├── src/
│   ├── __init__.py
│   ├── logger.py                            # Central logging config
│   ├── exceptions.py                        # CustomException wrapper
│   ├── utlis.py                             # (stub) shared helpers — NOTE the typo
│   ├── components/
│   │   ├── __init__.py
│   │   ├── data_ingestion.py                # ✅ implemented
│   │   ├── data_transformation.py           # (stub)
│   │   └── model_trainer.py                 # (stub)
│   └── pipeline/
│       ├── __init__.py
│       ├── train_pipeline.py                # (stub)
│       └── predict_pipeline.py              # (stub)
├── requirements.txt
├── setup.py                                 # Packaging as `mlopsProject`
├── LICENSE
└── README.md
```

## Current implementation status

| File | Status | Notes |
|------|--------|-------|
| `src/logger.py` | ✅ Done | Timestamped log files under `logs/` |
| `src/exceptions.py` | ✅ Done | `CustomException` with file/line detail |
| `src/components/data_ingestion.py` | ✅ Done | Reads CSV, train/test split, writes to `artifacts/` |
| `src/utlis.py` | 🚧 Empty stub | Intended for `save_object`, `evaluate_models`, etc. |
| `src/components/data_transformation.py` | 🚧 Empty stub | Intended for preprocessing / `ColumnTransformer` pipeline |
| `src/components/model_trainer.py` | 🚧 Empty stub | Intended for model selection & training |
| `src/pipeline/train_pipeline.py` | 🚧 Empty stub | Orchestrates ingestion → transformation → training |
| `src/pipeline/predict_pipeline.py` | 🚧 Empty stub | Loads artifacts and serves predictions |

## Architecture & data flow

The intended runtime flow (the standard for this project layout):

```
data_ingestion  →  data_transformation  →  model_trainer
   (split CSV)        (preprocess +          (fit models,
                       save preprocessor)      pick best, save model)
```

- **Components** are self-contained classes that each do one stage and return
  file paths to their outputs.
- **Config via dataclasses:** each component declares a `@dataclass` config
  (e.g. `DataIngestionConfig`) that holds the output artifact paths. Construct
  the config inside the component's `__init__` and read paths from
  `self.<component>_config.*`.
- **Artifacts** (intermediate CSVs, the fitted preprocessor, the trained model)
  are written to an `artifacts/` directory at the repo root. This directory is
  generated at runtime and is **not** committed (it is git-ignored — note
  `.gitignore` ignores `.artifacts`; the code writes to `artifacts/`).
- **Pipelines** are the entry points: `train_pipeline.py` chains the components
  to (re)train; `predict_pipeline.py` loads the saved preprocessor + model to
  score new input.

## Key conventions (follow these when adding code)

1. **Always use the project logger and exceptions.** At the top of any new
   module:
   ```python
   import sys
   from src.logger import logging
   from src.exceptions import CustomException
   ```
2. **Wrap component logic in try/except and re-raise as `CustomException`:**
   ```python
   try:
       ...
   except Exception as e:
       raise CustomException(e, sys)
   ```
   `CustomException` enriches the message with the script name and line number,
   so always pass `sys` as the second argument.
3. **Log at the start and key milestones of each step** with `logging.info(...)`,
   matching the style in `data_ingestion.py`.
4. **Config as dataclasses.** New components should declare a `@dataclass`
   config holding output paths under `artifacts/`, mirroring
   `DataIngestionConfig`.
5. **Components expose an `initiate_*` method** that runs the stage and returns
   the paths/objects the next stage needs.
6. **Make each module runnable standalone** with an
   `if __name__ == "__main__":` block for quick local testing (as
   `data_ingestion.py` does).
7. **Shared persistence helpers go in `src/utlis.py`** (e.g. a `save_object`
   that pickles the preprocessor/model). Reuse them instead of re-implementing
   serialization in each component.

### Known quirks to preserve (do not "fix" unless asked)

These are existing spellings the code depends on. Changing them silently will
break imports/callers:

- `src/utlis.py` — the filename is misspelled (not `utils.py`). Import it as
  `from src.utlis import ...`.
- `DataIngestion.intiate_data_ingestion` — method name is misspelled
  ("intiate"). Keep new pipeline callers consistent with the actual name, or
  rename everywhere at once.
- `intiate_data_ingestion` currently returns `(test_data_path,
  train_data_path)` — **test path first, then train**. Mind this order when
  consuming its output.

## Development workflow

### Setup

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# Optional editable install (uncomment `-e .` in requirements.txt first):
# pip install -e .
```

> `setup.py` packages the project as `mlopsProject` and reads its dependencies
> from `requirements.txt` via `get_requirements()`, which strips the `-e .`
> sentinel line.

### Running a component directly

```bash
python -m src.components.data_ingestion
# or
python src/components/data_ingestion.py
```

Run from the **repo root** so that `src` is importable and relative paths
(`notebook/data/stud.csv`, `artifacts/`) resolve correctly.

### Notebooks

```bash
jupyter notebook   # open files under notebook/
```

The notebooks are the source of truth for EDA findings and modeling choices;
new `src/` code should productionize what the notebooks prototype.

## Tooling

- **Language:** Python (standard CPython; no version is pinned — assume 3.8+).
- **Core libs:** pandas, numpy, scikit-learn, catboost, xgboost, seaborn,
  matplotlib, Flask (planned for serving), jupyter.
- **No test suite, linter, or CI** is configured yet. If you add tests, prefer
  `pytest` and place them in a top-level `tests/` directory.
- **Git ignores** build artifacts, `logs/`, `.env`, virtualenvs, and
  `.artifacts/`.

## Git & contribution workflow

- Default/integration branch: `main`.
- Make changes on a feature branch and open a **pull request** into `main`;
  push with `git push -u origin <branch>`.
- Write clear, descriptive commit messages (existing history uses short
  summaries like "Data Ingestion Component added").
- Do **not** commit generated `artifacts/`, `logs/`, model pickles, or secrets.

## When extending this project

Typical next steps, in order, each as a self-contained component that follows
the conventions above:

1. **`src/utlis.py`** — add `save_object(file_path, obj)` (and later
   `evaluate_models(...)`).
2. **`data_transformation.py`** — build a `ColumnTransformer`
   (`OneHotEncoder`/`StandardScaler` for categorical/numerical features),
   fit on train, transform train+test, save the preprocessor with
   `save_object`. Target column is `math_score`.
3. **`model_trainer.py`** — train several regressors (LinearRegression,
   RandomForest, XGBoost, CatBoost, …), pick the best by R², save the model.
4. **`train_pipeline.py`** — orchestrate ingestion → transformation → training.
5. **`predict_pipeline.py`** — load the saved preprocessor + model and expose a
   `predict(features)`; optionally add a Flask `app.py` for serving.
