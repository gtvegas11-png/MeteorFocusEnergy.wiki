# Welcome to the MeteorFocus Technical Asset Wiki

This documentation matrix serves as an open-source knowledge base detailing the mathematical frameworks, structural data engineering workflows, and quantitative transmission mechanisms used to translate raw atmospheric observations into market alpha.

---

## 🗺️ Core Documentation Directories

### 📈 Section 1: Quantitative Trading Weather Metrics
Deep-dive formulas used by systematic energy desks, power grids, and agricultural merchant houses to model consumer load profiles and inventory risk.
* **[[Cooling Degree Days (CDD)]]** — The mathematical specification for calculating structural air conditioning load surges across centralized power nodes like ERCOT.
* **[[Heating Degree Days (HDD)]]** — Thermodynamic calculations used by gas desks to project inventory drawdowns during extreme winter anomalies.
* **[[The Run Drift Index]]** — Metric tracking standard deviation shifts between consecutive weather model initializations.

### ⚙️ Section 2: Institutional Data Engineering & Ingestion
Production pipelines for connecting to cloud infrastructure nodes to parse, clean, and map multidimensional meteorological data blocks.
* **[[Parsing NOAA GFS GRIB2 Data via Python]]** — How to target NOAA S3 AWS buckets using `xarray` and the `cfgrib` matrix slicing engine without crashing high-frequency cloud containers.
* **[[Ensemble Consensus Matrix Modeling]]** — Handling the structural distribution profiles of multiple forecast variations simultaneously.
* **[[NOAA Data Sources & Methodology]]** — Documentation of the NOAA datasets, data processing workflows, and weather indicators powering MeteorFocus.
* **[[NOAA Station Network & Historical Observations]]** — Documentation of the 105-station network, historical observations, geographic coverage, and station-level analytics.
* **[[County-Level Weather Intelligence & Methodology]]** — Documentation of county-level NOAA observations, geographic processing, temperature layers, and HDD/CDD calculations.
---

## 🔴 MeteorFocus Live Intelligence

Explore weather observations, historical station records, county-level indicators, and regional energy weather conditions.

### 🖥️ [Open the Interactive MeteorFocus Dashboard](https://gtvegas11-png.github.io/meteorfocus/)
* **[[Legal Disclaimer and Liability Waiver]]** — Essential operational safeguards, risk disclosures, and regulatory parameter boundaries for systematic execution integrations.
## ⚡ Energy & Commodity Market Intelligence

MeteorFocus combines weather intelligence with reported energy data to provide additional context for energy operations and commodity research.

### National Energy Intelligence
- **Natural Gas:** U.S. marketed natural gas production from the EIA.
- **Electricity Generation:** U.S. electric power generation data from the EIA.

### Alaska Energy Intelligence
- **Natural Gas:** Alaska natural gas production.
- **Crude Oil:** Alaska crude oil production.
- **Electricity Sales:** Alaska retail electricity sales.
- **Renewable Generation:** Alaska renewable electricity generation.

### Weather-Driven Energy Indicators
- National and regional heating degree day (HDD) indicators.
- National and regional cooling degree day (CDD) indicators.
- Alaska GFS forecast-based HDD and CDD outlook.
- Degree-day calculations use a 65°F reference temperature.

### Data Sources & Methodology
- **NOAA Global Forecast System (GFS):** Forecast-based weather indicators.
- **NOAA/NWS:** Weather observations and station data where available.
- **U.S. Energy Information Administration (EIA):** Reported energy production, sales, and generation data.

**Important distinction:** EIA figures are reported energy statistics. GFS-derived HDD/CDD values are weather-based indicators, not measured energy demand, actual consumption, commodity prices, or validated price forecasts.
**Detailed documentation:** [[Energy & Commodity Market Intelligence](https://github.com/gtvegas11-png/meteorfocus/wiki/Home/Energy-and-Commodity-Market-Intelligence)](Energy-and-Commodity-Market-Intelligence)
---

## 🧭 Additional Weather Intelligence Documentation

### Alaska and Regional Coverage
* **[[Alaska Weather Intelligence and Methodology]]** — Alaska forecast indicators, borough-level weather data, station coverage, and energy context.
* **[[Regional Energy and Weather Intelligence]]** — Regional weather monitoring locations, energy-market context, and HDD/CDD indicators.

### Forecast and Geographic Methodology
* **[[NOAA Forecast Data & HDD-CDD Methodology]]** — GFS forecast processing, degree-day formulas, and calculation methodology.
* **[[County-Level Weather Intelligence and Methodology]]** — County-level weather datasets, geographic processing, and map indicators.

### Station Network Documentation
* **[[NOAA Station Network and Historical Observations]]** — Station-level weather observations, historical records, and network coverage.

### Dashboard Documentation
* **[[Dashboard Features and Navigation]]** — Overview of dashboard sections, navigation, and available intelligence features.