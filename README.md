# Road Traffic Injury Accidents in France (2015–2024)

An end-to-end data exploration, statistical modeling, and interactive visualization project analyzing bodily road traffic accidents (**BAAC** — *Bulletin d'Analyse des Accidents Corporels de la circulation routière*) in France from **January 1, 2015 to December 31, 2024**, using Python, Jupyter Notebook, and Plotly Dash.

---

## Dataset & Preprocessing Highlights

- **Source:** French official road accident records (BAAC dataset, published on `data.gouv.fr`).
- **Scope:** **564,198 accidents** (aggregated to one row per accident across 21 columns) over **2015–2024**, including **31,943 fatal accidents** (**5.66%**).
- **COVID-19 Lockdown Impact:** Annual volumes range from 54,402 (2024) to 60,701 (2017), except for **2020** with **47,744 accidents** and **2,780 fatalities** (compared to 3,392–3,655 fatalities in other years).
- **Data Harmonization & Cleaning:**
  - Unified schema and formatting differences between 2015–2018 and 2019+ records (delimiters, encoding, 2-digit vs. full years, GPS scaling by $10^5$, and 3/4-character department codes).
  - Excluded hospitalized injured counts due to the 2018 definition change.
  - Converted missing/unknown codes (`-1` and weather code `9`) into missing values (`NaN`).
  - Retained **107 department codes** (96 metropolitan departments including 2A/2B + 11 overseas departments/territories).
  - **GPS Coverage:** Missing in **10.11%** of records (~57,000 accidents), mostly prior to 2019 (50.7% in 2015, 68.8% in 2016, 87.3% in 2017, 96.8% in 2018, and **100%** from 2019 onward).

---

## Key Analytical Components

1. **Department-Level Severity & Volume:**
   - Computes `n_accidents`, `n_fatal`, `n_killed`, and `killed_per_1000` across departments with an interactive Plotly bar chart and year slider in Dash.
   - **Paris** records the highest accident count (**53,588**) but the lowest severity among the top 15 (**7.1 killed per 1,000 accidents**), alongside inner suburbs (93, 92, 94 around 9.6–10.0). Departments such as **Nord** (**85.8**), **Var** (**80.0**), **Seine-et-Marne** (**78.9**), and **Haute-Garonne** (**71.0**) show higher severity per 1,000 accidents, while **Bouches-du-Rhône** has the highest fatal accident count in the top 15 (**1,026**).

2. **Association Rule Mining (Apriori):**
   - Uses `mlxtend` (`min_support=0.003`, `max_len=4`) filtered on `Fatal=Yes` and ranked by **lift**.
   - Highlights combinations such as unlit night conditions (`Lighting=Night, no street lighting`), departmental roads (`Road=Departmental road`), specific collisions (`Other collision`, `Head-on (2 vehicles)`), and normal weather (`Weather=Normal`), reaching lift values around **~2.46 to 3.84** (confidence up to **~21.8%**).

3. **Time-Series Forecasting (Prophet):**
   - Models monthly accident counts (`ds`, `y`) with yearly seasonality while excluding lockdown months (March–May and November 2020), evaluating on the last 12 months (`MAE`, `MAPE_%`) and forecasting 12 months ahead with an 80% uncertainty interval.

4. **Spatial Clustering (DBSCAN):**
   - Applies `scikit-learn` `DBSCAN` using haversine distance (`eps_km=5.0`, `min_samples=15`, `only_fatal=True` by default) over mainland France on an interactive `scatter_map`, paired with a sensitivity helper (`dbscan_sensitivity`). Note that earlier years are under-represented due to missing GPS coordinates prior to 2019.

---

## Project Structure

```text
.
├── README.md
├── requirements.txt
├── Avenel_dashboard.html
└── Avenel_notebook.ipynb


