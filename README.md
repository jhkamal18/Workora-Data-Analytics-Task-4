# Workora Data Analytics Internship – Task 4
## Geospatial Data Analysis | Zephyrlink Fibre

**Prepared by:** Junaid Hasan Kamal  
**Programme:** Workora Data Analytics Internship  
**Task:** 4 of 7 – Geospatial Data Analysis

---

## Project Overview

This project focuses on identifying potential underserved cities for fibre broadband expansion in India using geospatial analysis.

The fictional company Zephyrlink Fibre wants to identify three promising expansion locations based on household size, customer penetration, broadband search demand and competitor presence.

## Objectives

- Clean and standardise geographical data.
- Identify and remove duplicate records.
- Validate city, state, PIN code and coordinate information.
- Analyse households, customers and revenue across six regions.
- Create an interactive geographical map using Folium.
- Identify underserved cities using opportunity scoring.
- Perform sensitivity analysis to test ranking stability.
- Recommend the top three potential expansion cities.

## Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Folium
- Matplotlib
- Jupyter Notebook
- GitHub

## Data Cleaning

| Description | Result |
|---|---:|
| Initial records | 217 |
| Duplicate rows removed | 6 |
| Final records | 211 |
| Cities covered | 76 |
| Missing coordinates after cleaning | 0 |
| Records outside India after cleaning | 0 |

Invalid or missing PIN codes were flagged instead of guessing replacement values.

## Regional Analysis

| Region | Territories | Customers | Penetration |
|---|---:|---:|---:|
| East | 22 | 5,173 | 0.16% |
| North | 68 | 20,170 | 0.22% |
| Northeast | 8 | 1,870 | 0.22% |
| Central | 14 | 4,543 | 0.25% |
| South | 57 | 22,925 | 0.27% |
| West | 42 | 25,861 | 0.31% |

**Key finding:** West has the highest reported customer penetration, while East has the lowest.

## Top 3 Expansion Opportunities

| Rank | City | State | Opportunity Score |
|---|---|---|---:|
| 1 | Patna | Bihar | 0.771 |
| 2 | Kanpur | Uttar Pradesh | 0.669 |
| 3 | Vellore | Tamil Nadu | 0.570 |

### Why these cities?

- **Patna:** Large household base and strong broadband demand.
- **Kanpur:** Large household base and good demand indicators.
- **Vellore:** Highest demand index among the top three and relatively low competition.

All three cities have zero recorded active customers in the supplied city-level output.

## Opportunity Scoring

The following weighted formula was used:

`Score = 0.40 × Household Index + 0.30 × Demand Index + 0.30 × (1 − Penetration Index) − 0.20 × Competitor Index`

The indicators were normalised before scoring.

## Sensitivity Analysis

Three alternative weighting scenarios were tested.

The top-three ranking remained unchanged:

1. Patna
2. Kanpur
3. Vellore

This supports the stability of the selected ranking under the tested weight changes.

## Interactive Map

The project includes an interactive Folium map showing territory locations across India.

- Circle size represents household scale.
- Tooltips provide territory details.
- A legend explains the marker meaning.

See `territories_map.html` in this repository.

## Project Files

- `Workora_Task_4_Geospatial_Analysis.ipynb` – Complete Python analysis.
- `Workora_Data_Analytics_Task_4_Geospatial_Report_Junaid_Hasan_Kamal_FINAL.pdf` – Final project report.
- `territories_map.html` – Interactive geographical map.

## Conclusion

The analysis identifies Patna, Kanpur and Vellore as the top three potential expansion opportunities based on the selected indicators.

These results are preliminary and should be validated through further market research before making actual expansion decisions.

## Limitations

Zephyrlink Fibre and all business measurements in this practice dataset are fictional. The results must not be used for real commercial decisions. The scoring also depends on selected weights and the available data snapshot.

---

**Workora Data Analytics Internship | Task 4 of 7**  
**Created by Junaid Hasan Kamal**
