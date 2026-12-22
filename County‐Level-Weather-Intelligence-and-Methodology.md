# County-Level Weather Intelligence and Methodology

## 1. Overview

MeteorFocus provides county-level weather intelligence using NOAA climate datasets and geographic boundary information.

The county intelligence module is designed to help users explore observed weather conditions across the contiguous United States through an interactive geographic interface.

The system combines weather measurements, geographic boundaries, and calculated indicators to provide a detailed view of local and regional weather conditions.

## 2. NOAA Data Sources

The county weather system uses NOAA nClimGrid Daily data.

nClimGrid provides gridded daily climate information across the contiguous United States.

MeteorFocus uses these datasets to derive county-level weather summaries.

Primary data categories include:

- Daily temperature
- Heating Degree Days (HDD)
- Cooling Degree Days (CDD)
- Precipitation

Official NOAA resource:

https://www.ncei.noaa.gov/products/land-based-station/nclimgrid-daily

## 3. County Geographic Boundaries

MeteorFocus uses U.S. county geographic boundaries to associate climate information with individual counties.

The geographic processing system uses Census TIGER boundary data and county identifiers to organize the county-level dataset.

The dashboard supports approximately 3,107 county and county-equivalent geographic areas.

County boundaries allow users to explore weather conditions at a more detailed geographic scale than a single national average.

## 4. Weather Indicators

### Temperature

The temperature layer displays county-level observed temperature information.

Temperature values provide context for local weather conditions and geographic differences.

### Heating Degree Days (HDD)

HDD estimates how far temperatures fall below a 65°F reference temperature.

Calculation:

`HDD = max(0, 65 - Temperature)`

Higher values indicate colder conditions and potentially greater heating requirements.

### Cooling Degree Days (CDD)

CDD estimates how far temperatures rise above a 65°F reference temperature.

Calculation:

`CDD = max(0, Temperature - 65)`

Higher values indicate warmer conditions and potentially greater cooling requirements.

### Precipitation

The precipitation layer displays county-level precipitation information derived from the NOAA climate dataset.

Precipitation values are converted and presented in the dashboard's selected measurement units.

## 5. Interactive County Map

The county intelligence module includes an interactive U.S. map.

Users can explore the available weather layers:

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
6. Loading the processed information into the interactive map.

This architecture separates dataset preparation from frontend map rendering.

## 7. Alaska Geographic Intelligence

MeteorFocus also includes a dedicated Alaska borough and census-area intelligence module.

Alaska requires separate geographic processing because its administrative boundaries and geographic coverage differ from the contiguous United States.

The Alaska module uses:

- Census TIGER geographic boundaries
- NOAA climate information
- Alaska-specific geographic processing
- Temperature and degree-day indicators

The Alaska dataset supports 30 borough and census-area geographic units.

Its geographic processing uses an Alaska-specific projected coordinate system (EPSG:3338) to support spatial calculations.

## 8. Data Coverage and Completeness

County-level datasets depend on the availability and publication schedule of the underlying NOAA data.

MeteorFocus displays dataset dates and coverage information to help users understand the period represented by the map.

Users should distinguish between:

- Observation date
- Dataset generation date
- Preliminary climate data
- Finalized historical climate data

Preliminary datasets may be revised as NOAA publishes updated information.

## 9. Methodological Limitations

County-level weather intelligence has several important limitations:

- Gridded climate estimates are not identical to measurements at individual weather stations.
- County-level summaries represent geographic estimates rather than conditions at every location within a county.
- Preliminary NOAA climate data may be revised.
- HDD and CDD are weather-derived indicators, not measured energy consumption.
- The 65°F reference temperature is a calculation convention.
- Geographic processing and data availability can affect county coverage.

The map should be used as a geographic weather intelligence tool rather than as a substitute for official local weather observations.

## 10. Project Applications

County-level weather intelligence supports:

- Regional weather comparisons
- Heating and cooling condition analysis
- Precipitation monitoring
- Geographic climate research
- Energy-market weather context
- Historical weather exploration

It complements MeteorFocus's national weather indicators, regional station network, Alaska intelligence, and energy-market modules.

---

**MeteorFocus**

*NOAA Weather Intelligence for Energy Markets*

County-level information is provided for informational and research purposes. NOAA and the U.S. Census Bureau remain the authoritative sources for their respective climate and geographic datasets.