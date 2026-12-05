## Data analysis

Run the notebooks in order. They all read from `data/`, so start Jupyter in this folder. Install the packages with `pip install -r requirements.txt` from the repo root.

| Notebook | What it does |
|---|---|
| `01_cleaning.ipynb` | Fixes country names, adds each country's region, and saves three tidy tables to `data/clean/`. |
| `02_eda.ipynb` | First look: each group's average over time, which countries moved, and who holds the top 20. |
| `03_why_cee_and_latin_america_are_happier.ipynb` | Tests whether CEE's and Latin America's rise is real (H1) and uses a regression to split each rise into the six WHR factors (H2). |

Charts are saved to `figures/`.
