# NOAA Data Sources & Methodology

## 1. Overview

MeteorFocus integrates publicly available NOAA weather datasets to support national weather monitoring, historical station analysis, county-level climate intelligence, and regional energy analytics.

The platform organizes raw weather observations into structured indicators that help users understand weather conditions and potential energy-demand impacts.

## 2. NOAA GHCN-Daily

**Global Historical Climatology Network Daily (GHCN-Daily)** provides historical daily weather observations from reporting stations.

MeteorFocus uses this dataset for its historical station network.

Available measurements may include:
- Daily maximum temperature
- Daily minimum temperature
- Precipitation
- Station geographic coordinates
- Historical observation dates

These observations support station-level temperature analysis and historical HDD/CDD calculations.

## 3. NOAA nClimGrid Daily

NOAA nClimGrid Daily provides gridded climate observations that can be used for county-level analysis.

MeteorFocus uses county-level data for:
- Average temperature
- Heating Degree Days (HDD)
- Cooling Degree Days (CDD)
- Precipitation

The county dataset is associated with U.S. geographic boundaries to support map visualization.

## 4. NOAA National Weather Service

The National Weather Service API provides weather observations and forecast information.

MeteorFocus uses NWS data for regional weather monitoring and current-condition displays.

Data availability depends on the reporting station, forecast office, and API response.

## 5. Heating and Cooling Degree-Day Methodology

MeteorFocus uses a 65°F reference temperature.

**Heating Degree Days:**

HDD = max(65°F − Daily Mean Temperature, 0)

**Cooling Degree Days:**

CDD = max(Daily Mean Temperature − 65°F, 0)

These indicators provide a standardized way to describe heating and cooling requirements.

## 6. Data Processing Workflow

The general processing workflow is:

1. Retrieve publicly available NOAA weather data.
2. Parse and organize observations.
3. Associate station observations with geographic coordinates.
4. Calculate temperature and degree-day indicators.
5. Organize county and station records into structured JSON datasets.
6. Display the processed information through MeteorFocus maps and dashboard components.

## 7. Data Quality and Limitations

Weather datasets may contain:
- Missing observations
- Preliminary measurements
- Reporting delays
- Station relocations
- Differences in measurement coverage

Historical and preliminary observations should be interpreted with these limitations in mind.

MeteorFocus does not guarantee that every displayed observation is final or complete.

## 8. Official Data References

- [[NOAA GHCN-Daily](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily)](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily)
- [[NOAA nClimGrid](https://www.ncei.noaa.gov/products/land-based-station/nclimgrid)](https://www.ncei.noaa.gov/products/land-based-station/nclimgrid)
- [[National Weather Service API](https://www.weather.gov/documentation/services-web-api)](https://www.weather.gov/documentation/services-web-api)

## 9. Project Integration

These datasets support the MeteorFocus platform's national monitoring, county intelligence, historical station network, and regional energy weather analysis.

For the live implementation, visit the [[MeteorFocus Dashboard](https://gtvegas11-png.github.io/meteorfocus/)](https://gtvegas11-png.github.io/meteorfocus/).