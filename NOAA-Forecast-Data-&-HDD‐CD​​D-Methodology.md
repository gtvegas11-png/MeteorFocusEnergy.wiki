# NOAA Forecast Data and HDD/CDD Methodology

## 1. Overview

MeteorFocus uses NOAA Global Forecast System (GFS) forecast data to provide weather intelligence for national and regional energy monitoring.

The GFS integration processes forecast temperature data to calculate weather-derived Heating Degree Days (HDD) and Cooling Degree Days (CDD).

These indicators help provide additional context for understanding weather conditions that may influence energy requirements.

## 2. NOAA Global Forecast System (GFS)

The Global Forecast System is a numerical weather prediction model operated by the National Centers for Environmental Prediction (NCEP), part of NOAA's National Weather Service.

GFS provides forecast information for atmospheric conditions, including:

- Temperature
- Wind
- Precipitation
- Atmospheric conditions

MeteorFocus uses GFS forecast temperature fields as inputs for its weather-derived energy indicators.

Official NOAA documentation:

https://www.ncei.noaa.gov/products/weather-climate-models/global-forecast

## 3. MeteorFocus GFS Processing Architecture

MeteorFocus uses a Python-based backend to retrieve and process GFS forecast data.

### Processing technologies

- Python
- FastAPI
- Herbie
- xarray
- NumPy
- pandas
- GRIB2 data processing

### Forecast configuration

- Model: NOAA GFS
- Data format: GRIB2
- Grid resolution: 0.25° 
- Forecast sampling used by the pipeline: 6-hour intervals
- Temperature units: Degrees Fahrenheit
- HDD/CDD reference temperature: 65°F

The backend processes forecast grid information and produces structured JSON responses for the MeteorFocus dashboard.

## 4. Heating Degree Days (HDD)

Heating Degree Days estimate how far the average temperature falls below a reference temperature.

MeteorFocus uses a reference temperature of 65°F.

Calculation:

`HDD = max(0, 65 - Temperature)`

Example:

If the calculated daily temperature is 40°F:

`HDD = 65 - 40 = 25`

A higher HDD value indicates colder weather conditions and potentially greater heating requirements.

## 5. Cooling Degree Days (CDD)

Cooling Degree Days estimate how far the average temperature rises above a reference temperature.

MeteorFocus uses the same 65°F reference temperature.

Calculation:

`CDD = max(0, Temperature - 65)`

Example:

If the calculated daily temperature is 80°F:

`CDD = 80 - 65 = 15`

A higher CDD value indicates warmer weather conditions and potentially greater cooling requirements.

## 6. Geographic Weighting

MeteorFocus uses latitude-area-weighted temperature calculations for its national GFS indicators.

This approach accounts for differences in the geographic area represented by forecast grid cells.

The national indicator is presented as a lower-48 proxy rather than an official national energy-demand measurement.

Alaska is processed separately through its dedicated forecast integration.

## 7. National and Alaska Forecast Integration

MeteorFocus provides separate forecast indicators for the contiguous United States and Alaska.

### National GFS endpoint

`/api/v1/indicators`

This endpoint provides national and regional forecast-derived weather indicators.

### Alaska GFS endpoint

`/api/v1/alaska/forecast`

This endpoint provides Alaska forecast information and daily HDD/CDD calculations.

The dashboard displays forecast dates, model-run information, available samples, and data completeness where provided by the API.

## 8. Forecast Completeness

Forecast calculations depend on the availability of model fields and forecast samples.

MeteorFocus distinguishes between complete and partial forecast periods.

- **Complete:** The expected forecast samples for the period are available.
- **Partial:** Only some expected samples are available.
- **Unavailable:** Required forecast information could not be retrieved or processed.

Partial forecast periods should be interpreted with appropriate caution.

## 9. Energy Market Applications

Weather conditions can influence heating and cooling requirements.

MeteorFocus presents HDD and CDD indicators to provide weather context for:

- Natural gas demand analysis
- Electricity consumption research
- Regional heating and cooling conditions
- Seasonal weather comparisons
- Energy-market monitoring

These indicators are weather-derived estimates and are not direct measurements of energy consumption.

## 10. Methodological Limitations

MeteorFocus GFS indicators have several important limitations:

- Forecast temperatures are model estimates rather than direct observations.
- Forecast accuracy can vary by location and forecast horizon.
- A 65°F reference temperature is a calculation convention, not a universal energy-demand threshold.
- The national indicator is a geographic proxy.
- Partial forecast periods may not represent a complete day.
- HDD and CDD values do not independently predict electricity or natural gas consumption.
- The platform does not claim a validated utility load forecasting model.
- Weather-derived indicators are not commodity-price forecasts.

## 11. Project Scope

The GFS integration is part of MeteorFocus's broader weather intelligence architecture.

It complements:

- NOAA and National Weather Service observations
- County-level weather intelligence
- Alaska station monitoring
- Regional forecast monitoring
- Historical weather information
- Energy and commodity market intelligence

The goal is to provide a unified platform for exploring weather conditions and their potential relevance to energy operations.

---

**MeteorFocus**

*NOAA Weather Intelligence for Energy Markets*

Weather-derived indicators are provided for informational and research purposes. NOAA remains the authoritative source for official weather forecasts and observations.