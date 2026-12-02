# Student Sleep Patterns

Exploratory analysis of student sleep, study time, screen time and physical activity, with a Streamlit dashboard and a FastAPI interface.

## What is included

- A Jupyter notebook and Python export for exploratory analysis.
- Pandas transformations, derived free time, and Matplotlib/Seaborn visualizations.
- A Streamlit interface for browsing charts.
- FastAPI endpoints: `GET /data?start=0&limit=10` and `POST /data`.

## Data and interpretation

Source: [Student Sleep Patterns on Kaggle](https://www.kaggle.com/datasets/arsalanjamal002/student-sleep-patterns/data). A CSV is included in `data/`.

The analysis explores associations with sleep quality. Weak correlations in this dataset do not establish that lifestyle factors have no effect on sleep. Derived free time is calculated from other activity columns, so its correlations are partly mechanical.

## Repository guide

| Path | Purpose |
|---|---|
| `dsba_python_project_sleep_patterns-3.ipynb` | Exploratory notebook |
| `dsba_python_project_sleep_patterns-3.py` | Python export |
| `app/data_processing.py` | Data loading, transformations and chart functions |
| `app/main.py` | FastAPI routes |
| `app/streamlit_app.py` | Dashboard |
| `requirements.txt` | Existing environment dependencies |

## Running and current limitations

From the repository root, install the dependencies in a virtual environment:

```bash
pip install -r requirements.txt
```

The existing entry points are:

```bash
uvicorn app.main:app --reload
streamlit run app/streamlit_app.py
```

**The app is currently a prototype:** `load_data()` reads from a hard-coded remote API rather than the bundled CSV. Its availability is not guaranteed. Pointing that address at the same local FastAPI app would cause recursive requests. Local use requires changing the loader to read the bundled CSV and checking the expected units before serving data. POST writes to a CSV while reads use the remote source, so persistence is not consistent. These commands document entry points, not a verified working deployment.

## Portfolio context

An educational project demonstrating exploratory analysis, visualization and basic API/dashboard development. The related `dsba-python-sleep-student-patterns` repository contains an earlier closely related version.
