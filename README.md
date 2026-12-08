# FireRisk Madrid | DataMad 2026

**Wildfire Risk Prediction & Resource Planning**

![Python](https://img.shields.io/badge/Python%203-D4E5F7?style=flat-square&logo=python&logoColor=365C80)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-F7D5E3?style=flat-square)
![DataMad](https://img.shields.io/badge/DataMad%202026-E5DAF5?style=flat-square)

FireRisk Madrid is a project from the DataMad 2026 Datathon focused on wildfire prevention in the Community of Madrid through data analysis and machine learning.

The idea behind the project was to combine historical wildfire records, weather data, territorial information and climate simulations to estimate wildfire risk in different municipalities and help plan the distribution of preventive resources.

[View project presentation](./FireRisk-DATAMAD-PRESENTACIÓN.pdf)

![FireRisk Madrid](./docs/demo/home.png)

---

## Problem & Objectives

Wildfires are a major environmental problem, and the resources available for prevention are limited. Our goal was to explore how data could help identify municipalities that need more attention and improve preventive planning.

The main objectives of the project were:

- Identify municipalities with higher wildfire risk.
- Analyse historical, geographical and temporal patterns.
- Study the relationship between weather conditions and wildfires.
- Estimate daily and monthly wildfire risk.
- Explore future climate scenarios.
- Simulate the distribution of preventive resources.
- Present the results through an interactive web application.

## Project overview

| Indicator | Value |
| :--- | ---: |
| Municipalities analysed | 179 |
| Historical wildfire records | 5,208 |
| Verified records for modelling | 1,052 |
| Historical period | 2006–2023 |
| Modelling period | 2020–2023 |
| Future climate scenarios | 2027–2030 |
| Weather forecast horizon | 7 days |

---

## Methodology

### 📁 01 — Data Collection & Integration

We collected information from different open data sources, including historical wildfire records, weather data, population, municipal boundaries, climate simulations and high-risk wildfire areas.

![Open Data](https://img.shields.io/badge/Open%20Data-D4E5F7?style=flat-square)
![Data Collection](https://img.shields.io/badge/Data%20Collection-D4E5F7?style=flat-square)
![Data Integration](https://img.shields.io/badge/Data%20Integration-D4E5F7?style=flat-square)

### 📁 02 — Data Preprocessing

Before training the models, the datasets had to be cleaned and combined.

- Data cleaning and transformation.
- Integration using INE municipal codes.
- Daily and monthly aggregation of weather variables.
- Handling of missing values.
- Integration of geographical and temporal information.

![Pandas](https://img.shields.io/badge/Pandas-D4E5F7?style=flat-square)
![Data Cleaning](https://img.shields.io/badge/Data%20Cleaning-D4E5F7?style=flat-square)
![Preprocessing](https://img.shields.io/badge/Preprocessing-D4E5F7?style=flat-square)

### 📁 03 — Risk Modelling

We used logistic regression with L2 regularisation to estimate the probability of at least one wildfire occurring in a municipality during a given period.

Different models were compared using combinations of the following variables:

- Historical wildfire frequency.
- Municipality.
- Month and calendar variables.
- Weather conditions.
- Territorial characteristics.

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-F7D5E3?style=flat-square)
![Logistic Regression](https://img.shields.io/badge/Logistic%20Regression-F7D5E3?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7D5E3?style=flat-square)

### 📁 04 — Model Evaluation

The models were evaluated using ROC-AUC, Average Precision, Brier Score, Log Loss, Precision, Recall, F1-Score and confusion matrices.

![Model Evaluation](https://img.shields.io/badge/Model%20Evaluation-F7D5E3?style=flat-square)
![Classification](https://img.shields.io/badge/Classification-F7D5E3?style=flat-square)

### 📁 05 — Visualisation & Resource Planning

The results were integrated into a web application where users can explore wildfire risk, compare municipalities, check weather forecasts and simulate the distribution of preventive resources.

![Data Visualisation](https://img.shields.io/badge/Data%20Visualisation-E5DAF5?style=flat-square)
![Geospatial Data](https://img.shields.io/badge/Geospatial%20Data-E5DAF5?style=flat-square)
![Web Development](https://img.shields.io/badge/Web%20Development-E5DAF5?style=flat-square)

---

## Application features

### 01 — Historical Wildfire Observatory

Interactive map showing historical wildfire records across the 179 municipalities of the Community of Madrid, with municipal information and temporal patterns.

![Historical Observatory](./docs/demo/home.png)

### 02 — Municipal Profile

Individual profiles for each municipality, allowing users to compare historical wildfire records with estimated risk probabilities.

![Municipal Profile](./docs/demo/profile.png)

![Municipal Profile Analysis](./docs/demo/profile2.png)

### 03 — Future Climate Scenarios

Exploration of possible changes in wildfire risk between 2027 and 2030 using CMIP6 climate simulations.

![Climate Scenarios](./docs/demo/season.png)

### 04 — Weather Forecast

Seven-day weather forecasts for each municipality, including temperature, precipitation and wind data obtained from Open-Meteo.

![Weather Forecast](./docs/demo/weather.png)

### 05 — Resource Allocation Simulator

The simulator distributes a limited number of preventive visits among municipalities based on their historical monthly wildfire probabilities.

Users can select:

- Planning month.
- Number of municipalities.
- Number of available preventive visits.

The allocation is calculated using proportional distribution and the largest remainder method, ensuring that the total number of assigned visits matches the available resources.

Results can also be exported as a CSV file.

![Resource Allocation Simulator](./docs/demo/planning.png)

---

## Model results

### Monthly model

| Model | ROC-AUC | AP | Brier Score |
| :--- | ---: | ---: | ---: |
| Global prevalence | 0.5000 | 0.0764 | 0.0709 |
| Monthly frequency | 0.6626 | 0.1186 | 0.0716 |
| Municipality + month | 0.7571 | 0.2048 | **0.0700** |
| Climate and territory | 0.7280 | 0.1636 | 0.0717 |
| Hybrid model | **0.7621** | **0.2063** | 0.0709 |

The hybrid model obtained the highest ROC-AUC and Average Precision, while the municipality and month model obtained the lowest Brier Score.

### Daily model

| Model | ROC-AUC |
| :--- | ---: |
| Global prevalence | 0.5000 |
| Calendar | 0.6691 |
| Municipality + calendar | 0.7596 |
| Municipality + calendar + antecedent weather | **0.7694** |

Adding antecedent weather variables improved the ROC-AUC of the daily model.

These results are based on retrospective evaluations. Further validation would be needed before using the models in a real operational environment.

[Technical documentation](./docs/PAPER_TECNICO.md)

---

## Project structure

```text
FireRisk-DataMad-2026/
│
├── data/
│   ├── processed/
│   └── weather/
│
├── docs/
│   ├── demo/
│   ├── FUENTES_DE_DATOS.md
│   ├── LIMITACIONES.md
│   ├── PAPER_TECNICO.md
│   └── PREDICCION_CAMPANAS.md
│
├── models/
├── results/
├── scripts/
├── sources/
├── src/
├── tests/
│
├── web/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── daily.js
│   ├── science.js
│   └── weather.js
│
├── app.py
├── requirements.txt
├── start_windows.bat
├── start_mac_linux.sh
├── LICENSE
└── README.md
```

## Data sources

| Source | Data |
| :--- | :--- |
| Community of Madrid | Weather, population and geographical data |
| EGIF — MITECO | Historical wildfire records |
| Open-Meteo | Weather forecasts |
| CMIP6 | Climate simulations |
| Annual Wildfire Plan | High-risk wildfire areas |

- [Community of Madrid Open Data Portal](https://datos.comunidad.madrid/)
- [Open-Meteo](https://open-meteo.com/)
- [MITECO](https://www.miteco.gob.es/)

[Full list of data sources and attributions](./docs/FUENTES_DE_DATOS.md)

---

## Getting started

### Requirements

- Python 3.10 or higher.
- Web browser.

### macOS & Linux

```bash
sh start_mac_linux.sh
```

### Windows

Double-click the `start_windows.bat` file.

### Manual execution

```bash
python3 app.py
```

On Windows, you can also use:

```bash
python app.py
```

Open the application at:

[http://127.0.0.1:8501](http://127.0.0.1:8501)

The demo uses Python's standard library, so there is no need to install the model training dependencies.

An internet connection is required to update weather forecasts.

---

## Documentation

- [DataMad presentation (PDF)](./FireRisk-DATAMAD-PRESENTACIÓN.pdf)
- [DataMad presentation (PowerPoint)](./FireRisk-DATAMAD-PRESENTACIÓN.pptx)
- [Technical report](./docs/PAPER_TECNICO.pdf)
- [Climate prediction methodology](./docs/PREDICCION_CAMPANAS.md)
- [Data sources](./docs/FUENTES_DE_DATOS.md)
- [Limitations](./docs/LIMITACIONES.md)

## Technologies

**Programming & Data Processing**

`Python` · `Pandas` · `NumPy` · `SciPy` · `OpenPyXL`

**Machine Learning**

`Scikit-learn` · `Logistic Regression` · `L2 Regularisation` · `Model Evaluation`

**Web Development**

`HTML` · `CSS` · `JavaScript` · `Python HTTP Server`

**Data Formats & Version Control**

`CSV` · `JSON` · `GeoJSON` · `Excel` · `Git` · `GitHub`

---

## Potential impact

With this project, we wanted to explore how data engineering and machine learning can be applied to an environmental problem.

FireRisk Madrid could help identify priority areas, improve preventive planning and make environmental data easier to understand.

## Credits & License

Team project from DataMad 2026.

[Original repository](https://github.com/alejandracostag/FireRisk-DataMad-2026) · [MIT License](./LICENSE)
