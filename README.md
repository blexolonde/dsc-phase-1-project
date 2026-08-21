# Aviation Accident Data Analysis

## Project Objective

This project analyzes NTSB aviation accident records to identify the conditions, aircraft types, and flight phases most associated with risk — providing stakeholders with data-driven guidance for entering the aviation business.

**Scope:**
- Clean and structure a large, real-world accident dataset for reliable analysis
- Use descriptive statistics and visualization to surface patterns in accident frequency, injury severity, weather conditions, aircraft type, and flight phase
- Translate findings into concrete, actionable recommendations for stakeholders evaluating risk in the aviation industry

**Out of scope:** This project does not use inferential statistics or machine learning. All conclusions are drawn from descriptive analysis — measures of central tendency, distributions, and visual trends — rather than predictive modeling or hypothesis testing.

---

## Introduction

Aviation safety is a critical concern for regulators, airlines, and prospective business owners alike. Every accident carries not only human cost but also financial, reputational, and operational risk for the organizations involved. Understanding *where* and *under what conditions* accidents occur is essential for anyone making decisions about entering or operating within the aviation industry.

This project explores a large, real-world dataset of U.S. aviation accidents to uncover patterns in when, where, and how these incidents happen — examining injury severity, weather conditions, aircraft manufacturer, flight phase, and purpose of flight.

The intended audience includes aviation authorities, airlines, safety analysts, and — most directly — a stakeholder evaluating whether and how to enter the aviation business.

---

## Repository Structure

```
dsc-phase-1-project-main/
├── data/                       # raw dataset (see Data Source below)
├── files/                      # PDF report and presentation slides
├── notebooks/
│   └── aviation_notebook.ipynb # working notebook: cleaning + EDA
├── images/                     # exported chart images used in this README
├── CONTRIBUTING.md
├── LICENSE.md
└── README.md
```

---

## Data Source

**Dataset:** NTSB Aviation Accident Database
**Source:** [Kaggle — Aviation Accident Database & Synopses](https://www.kaggle.com/datasets/khsamaha/aviation-accident-database-synopses)
**Provider:** National Transportation Safety Board (NTSB)

Download the dataset from the link above and place `Aviation_Data.csv` inside a `data/` folder at the root of this repo before running the notebook.

---

## Data Cleaning

The raw dataset contained **90,348 records across 31 columns**. Key cleaning steps:

- Standardized column names for consistency and readability
- Removed duplicate records using unique event IDs
- Parsed event dates into proper datetime format
- Extracted fatal injury counts from text fields (e.g. `"Fatal(2)"`) using regex, and used them to backfill missing values in the numeric injury column
- Filled missing weather conditions with `'UNK'` rather than dropping them
- Dropped columns with more than 12,000 missing values
- Dropped rows missing the critical `Flight_Phase` field
- Removed remaining rows with scattered missing values

**Result:** a clean, analysis-ready dataset of **57,392 records across 19 columns**, exported to `aviation_data_clean.csv`.

---

## Key Findings

**Accidents over time** — accident frequency has trended downward since peaking in the early 1980s.

![Accidents over time](images/accidents_over_time.png)

**Injury distribution (1980 onward)** — injury severity is heavily right-skewed: most accidents result in zero or minimal injuries, with fatal outcomes concentrated in a smaller subset.

![Injuries since 1980](images/injuries_since_1980.png)

**Weather condition vs. flight phase** — most accidents occur in visual (VMC), not instrument (IMC), weather conditions, suggesting pilot judgment and complacency in "easy" conditions is a larger risk factor than weather itself.

![Accidents by weather and flight phase](images/accidents_by_weather_and_phase.png)

**Fatal injuries by aircraft make** — certain manufacturers, including Boeing and Bell, show disproportionately high fatal injury counts.

![Fatal injuries by aircraft make](images/fatal_injuries_by_aircraft_make.png)

**Purpose of flight vs. aircraft damage** — personal flights account for the largest share of accidents, far more than commercial or instructional flights.

![Purpose of flight vs aircraft damage](images/purpose_of_flight_vs_damage.png)

**Fatal and serious injuries by flight phase** — injury severity varies meaningfully across flight phases, pointing to specific stages of flight where risk concentrates most.

![Injuries by flight phase](images/injuries_by_flight_phase.png)

---

## Recommendations for Aviation Business Stakeholders

1. **Treat personal/private aviation as the highest-risk segment.** Factor this into insurance planning, liability exposure, and safety infrastructure from the outset.
2. **Prioritize pilot training and decision-making, not just instrument capability.** Recurrent training programs should weight clear-weather judgment as heavily as instrument proficiency.
3. **Apply model-level due diligence when selecting aircraft.** Evaluate safety history at the specific aircraft model level rather than by manufacturer alone.
4. **Read the declining accident trend as a positive market signal.** Industry-wide improvements support market entry rather than discouraging it.
5. **Design safety protocols around flight phase, not just aircraft type.** Tailor training and procedures to the specific phases where risk concentrates.

**Bottom line:** the data supports entering the aviation market, but the greatest returns on safety investment come from addressing personal aviation risk and clear-weather pilot behavior — areas that intuition often overlooks in favor of bad-weather and commercial-aviation concerns.

---

## Limitations

- **Geographic skew:** the dataset is dominated by U.S. incidents, so findings may not generalize globally.
- **Missing data and record age:** cleaning removed roughly 37% of the original dataset (90,348 → 57,392 rows), which may under-represent certain eras or incident types.
- **No exposure normalization:** fatal injury counts by manufacturer reflect raw totals, not rates. Manufacturers with more aircraft in operation would naturally accumulate higher counts regardless of relative safety.
- **No causal claims:** this analysis is descriptive, not inferential.

---

## Future Work

- Normalize accident and fatality counts by flight hours or fleet size to calculate true risk **rates**
- Incorporate more recent years of data, if available
- Add geographic analysis using latitude/longitude fields to identify regional risk hotspots
- Build a predictive model to estimate accident severity based on flight phase, weather, and aircraft type

---

## Tools & Approach

**Python** (Pandas, NumPy) for data cleaning and regex-based feature extraction, **Matplotlib/Seaborn** for exploratory visualization, and **Tableau** for the interactive dashboard layer.

---

## Dashboard

*An interactive Tableau dashboard exploring these trends will be linked here.*

## Additional Materials

The `files/` folder contains the full PDF report and presentation slides for this project.

---

## Author

<ul>
  <li><strong>Name</strong>: <em>Blex Olonde</em></li>
  <li><strong>GitHub</strong>: <a href="https://github.com/blexolonde/" target="_blank">https://github.com/blexolonde/</a></li>
  <li><strong>Website</strong>: <a href="https://blexolonde.com" target="_blank">https://blexolonde.com</a></li>
</ul>