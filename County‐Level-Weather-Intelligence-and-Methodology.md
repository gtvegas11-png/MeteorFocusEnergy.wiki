# County-Level Weather Intelligence and Methodology

## 1. Overview

MeteorFocus provides county-level weather intelligence using NOAA climate datasets and geographic boundary information.

The county intelligence module allows users to explore observed weather conditions across the contiguous United States through an interactive geographic interface.

The system combines weather measurements, geographic boundaries, and calculated indicators to provide detailed local and regional weather information.

## 2. NOAA Data Sources

The contiguous U.S. county weather system uses NOAA nClimGrid Daily data.

nClimGrid provides gridded daily climate information that supports geographic weather analysis.

MeteorFocus uses these datasets to derive county-level weather summaries.

Primary data categories include:

- Daily temperature
- Heating Degree Days (HDD)
- Cooling Degree Days (CDD)
- Precipitation

Official NOAA resource:

[NOAA nClimGrid Daily](https://www.ncei.noaa.gov/products/land-based-station/nclimgrid-daily)

## 3. County Geographic Boundaries

MeteorFocus uses U.S. county geographic boundaries to associate climate information with individual counties.

The geographic processing system uses Census TIGER boundary data and county identifiers to organize the county-level dataset.

The dashboard supports approximately 3,107 county and county-equivalent geographic areas.

County boundaries allow users to explore weather conditions at a more detailed geographic scale than a single national average.

## 4. Available Weather Indicators

### Temperature

The temperature layer displays county-level observed temperature information and geographic differences.

### Heating Degree Days (HDD)

HDD estimates how far temperatures fall below a 65°F reference temperature.

`HDD = max(0, 65 - Temperature)`

Higher values indicate colder conditions and potentially greater heating requirements.

### Cooling Degree Days (CDD)

CDD estimates how far temperatures rise above a 65°F reference temperature.

`CDD = max(0, Temperature - 65)`

Higher values indicate warmer conditions and potentially greater cooling requirements.

### Precipitation

The precipitation layer displays county-level precipitation information derived from the NOAA climate dataset.

Precipitation values are converted and presented in the dashboard's selected measurement units.

## 5. Interactive County Map

The county intelligence module includes an interactive U.S. map.

Users can explore four primary weather layers:

- Temperature
- HDD
- CDD
- Precipitation

The map allows users to examine geographic differences between counties and identify broader regional weather patterns.

The dashboard includes a date indicator showing the observation date associated with the displayed dataset.

## 6. Dataset Processing

County-level weather information is processed into a structured JSON dataset for use by the dashboard.

The processing workflow includes:

1. Retrieving NOAA climate information.
2. Processing daily weather variables.
3. Associating weather information with county geographic areas.
4. Calculating HDD and CDD indicators using the 65°F reference.
5. Organizing county records into a dashboard-compatible dataset.
6. Loading processed information into the interactive map.

This architecture separates dataset preparation from frontend map rendering.

## 7. Current Contiguous U.S. Dataset

The preliminary October 2026 county dataset contains:

- 3,107 county and county-equivalent records.
- Temperature, HDD, CDD, and precipitation fields.
- Observations through October 25, 2026.

**Important:** This dataset represents a preliminary historical snapshot, not a continuously updated live county feed. Preliminary climate data may be revised as NOAA publishes updated information.

## 8. Alaska Geographic Intelligence

MeteorFocus also includes a dedicated Alaska borough and census-area intelligence module.

Alaska requires separate geographic processing because its administrative boundaries and geographic coverage differ from the contiguous United States.

The Alaska module uses:

- Census TIGER geographic boundaries
- NOAA climate information
- Alaska-specific geographic processing
- Temperature and degree-day indicators

The Alaska dataset supports 30 borough and census-area geographic units.

Its geographic processing uses the Alaska Albers Equal Area projected coordinate system (EPSG:3338) to support spatial calculations.

## 9. Data Coverage and Completeness

County-level datasets depend on the availability and publication schedule of their underlying climate sources.

MeteorFocus uses dataset dates and coverage information to help users understand the period represented by the map.

Users should distinguish between:

- Observation date
- Dataset generation date
- Preliminary climate data
- Finalized historical climate data

Preliminary datasets may be revised as NOAA publishes updated information.

## 10. Methodological Limitations

County-level weather intelligence has several important limitations:

- Gridded climate estimates are not identical to measurements at individual weather stations.
- County-level summaries represent geographic estimates rather than conditions at every location within a county.
- Preliminary NOAA climate data may be revised.
- HDD and CDD are weather-derived indicators, not measured energy consumption.
- The 65°F reference temperature is a calculation convention.
- Geographic processing and data availability can affect county coverage.

The map should be used as a geographic weather intelligence tool rather than as a substitute for official local weather observations.

## 11. Project Applications

County-level weather intelligence supports:

- Regional weather comparisons
- Heating and cooling condition analysis
- Precipitation monitoring
- Geographic climate research
- Energy-market weather context
- Historical weather exploration

It complements MeteorFocus's national weather indicators, regional station network, Alaska intelligence, and energy-market modules.

## 12. Future Development

Potential improvements include:

- Expanded historical county coverage
- Additional observation months
- Improved Alaska and Hawaii coverage
- Temperature anomaly layers
- Regional heating and cooling demand comparisons
- Historical county trend analysis

---

**MeteorFocus**

*NOAA Weather Intelligence for Energy Markets*

County-level information is provided for informational and research purposes. NOAA and the U.S. Census Bureau remain the authoritative sources for their respective climate and geographic datasets.