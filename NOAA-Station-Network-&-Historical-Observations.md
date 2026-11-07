# NOAA Station Network & Historical Observations

## 1. Overview

MeteorFocus includes a network of 105 NOAA weather stations used to display historical daily weather observations across selected U.S. locations.

The network provides geographically distributed observation points for examining temperature, precipitation, and heating and cooling degree-day patterns.

## 2. Primary Data Source

The historical station dataset is sourced from NOAA's Global Historical Climatology Network Daily (GHCN-Daily).

Official source:

https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily

GHCN-Daily provides historical station measurements collected through NOAA's climate observation network.

## 3. Station Network Coverage

The current MeteorFocus dataset contains 105 station records.

The network includes locations in:
- Alaska
- Hawaii
- The continental United States

Station coverage is determined by the locations included in the current dataset.

## 4. Available Station Information

Depending on the station and observation date, the dashboard can display:

- Station name
- Geographic coordinates
- Historical observation dates
- Temperature
- Heating Degree Days (HDD)
- Cooling Degree Days (CDD)
- Precipitation

The station interface also provides historical date selection and trend visualizations.

## 5. Degree-Day Calculations

MeteorFocus uses a 65°F reference temperature.

**HDD:**

HDD = max(65°F − Daily Mean Temperature, 0)

**CDD:**

CDD = max(Daily Mean Temperature − 65°F, 0)

These calculations provide standardized indicators of heating and cooling conditions.

## 6. Data Architecture

The station observations are processed into structured JSON datasets.

The processing workflow includes:

1. Retrieve historical NOAA station records.
2. Organize observations by station identifier.
3. Associate stations with geographic coordinates.
4. Calculate derived weather indicators.
5. Divide large datasets into smaller files for efficient delivery.
6. Load station records into the MeteorFocus dashboard.

## 7. Data Quality Considerations

Station records may have:
- Missing daily measurements
- Different observation periods
- Reporting delays
- Changes in station location or equipment

Not every station necessarily reports every measurement for every date.

Historical observations should be interpreted with these limitations in mind.

## 8. Dashboard Integration

The MeteorFocus station network is displayed through interactive geographic markers.

Users can select stations to explore historical observations and available weather indicators.

Live dashboard:

https://gtvegas11-png.github.io/meteorfocus/

## 9. Future Development

Potential improvements include:
- Expanded station coverage
- Additional historical datasets
- Station comparison tools
- Regional temperature anomaly analysis
- Improved historical trend visualizations