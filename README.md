# Dallas Clearance Project

How often are Dallas homicides solved, and has that changed? This project audits 61 years of FBI data on 14,157 Dallas homicides and presents the answer as an interactive Streamlit dashboard with a companion HTML website.

**Live demo:** [dallas-homicide-clearance.streamlit.app](https://dallas-homicide-clearance.streamlit.app/)

**Headline finding:** nine in ten Dallas homicides were cleared between 1965 and 1974. Since 2014, 54%.

![Dallas Clearance Project website](docs/screenshot.png)

## What it does

- **Series:** clearance rate by year, 1965–2025, with a year-range filter that drives every tab.
- **Audit & Data Gaps:** runs every year through the same checks (impossible rates, sudden swings, one-year spikes) and compares the FBI figures with the City of Dallas's own incident data.
- **Map:** one dot per homicide, open or closed, from the Washington Post and City of Dallas data, on a street or satellite map.
- **What-If:** how many more cases would have been cleared if Dallas had held a chosen clearance rate, and what clearance a regression on DFW unemployment (FRED) would expect.
- **Model:** logistic regression, decision tree and neural network predicting whether a case stays unsolved, compared against a majority-class baseline.
- **Sources & Method:** every data source, definition and library used.

The same findings are also published as a plain HTML website, built from Jinja templates and served by the same Streamlit app.

## Tech

Python, pandas, Streamlit, scikit-learn, statsmodels, Folium, SQLite, Jinja2, pytest.

## Team

Built as a team project for ITSS/OPRE 3312 at UT Dallas by team DayOne: Albin Abraham Mathew, Tanveer Mangat, Jotish Chowdary Boddu and Jasreet ([@Jasreet718](https://github.com/Jasreet718)).

My part (Albin):
- Redesigned the dashboard: skyline hero, sticky year filter, card layout, theme, and the Sources & Method tab.
- Built the HTML website version (templates, CSS, year-filter script) and had Streamlit serve it, so one server hosts both.
- Built the satellite case map.
- Pulled Dallas police incident data from the city's open-data API into SQLite and wrote the SQL queries behind it.

## Run it locally

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run src/app.py           # run from the repo root
```

- Dashboard: http://localhost:8501
- Website: http://localhost:8501/app/static/site/index.html (or the "Website version" button in the dashboard)

Run the tests with `pytest`.

The processed data the app needs is already in `reports/`. To rebuild it from the raw sources:

```bash
python -m src.get_data             # downloads the raw data into data/ (not committed)
python -m src.series               # writes reports/dallas_series.csv
```

## How it's organized

- `src/app.py`: the dashboard. It reads only `reports/` and does its arithmetic through `src/clearance.py`, which is tested in `tests/test_clearance.py`.
- `src/build_site.py`, `src/web/`: the HTML website. It is built into `src/static/site/` when the app starts; `python -m src.build_site` rebuilds it by hand.
- `.streamlit/config.toml`, `src/app.css`: theme and layout.
- `reports/`: processed data, the case map, model notes and the factor write-up.

## Data sources

- Murder Accountability Project, UCR homicide and clearance data (UCR65_25), murderdata.org, accessed 2026-11-11.
- City of Dallas OpenData, police incidents, June 2014–present.
- FRED, DFW-Arlington unemployment rate (`LAUMT481910000000003A`).
- The Washington Post, Unsolved Homicide Database, github.com/washingtonpost/data-homicides, 2018. CC BY-NC-SA 4.0. Victim names are dropped on load; analysis is aggregate only.
- Skyline photo: Carol M. Highsmith, Library of Congress, public domain.
