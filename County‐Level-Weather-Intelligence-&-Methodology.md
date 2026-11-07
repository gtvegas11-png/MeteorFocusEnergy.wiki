# County-Level Weather Intelligence & Methodology

## 1. Overview

MeteorFocus provides county-level weather intelligence using NOAA climate observations organized by geographic area.

The county intelligence system allows users to examine temperature, precipitation, and derived heating and cooling demand indicators across U.S. counties.

## 2. Primary Data Source

The county dataset uses NOAA nClimGrid Daily.

Official source:

https://www.ncei.noaa.gov/products/land-based-station/nclimgrid

The dataset provides gridded climate information that supports geographic weather analysis.

## 3. Available Weather Layers

The MeteorFocus county map supports four primary visualization layers:

- **Temperature:** Daily average temperature.
- **Heating Degree Days (HDD):** An indicator of heating requirements.
- **Cooling Degree Days (CDD):** An indicator of cooling requirements.
- **Precipitation:** Daily precipitation measurements.

## 4. Degree-Day Methodology

MeteorFocus uses a 65°F reference temperature.

**Heating Degree Days:**

HDD = max(65°F − Daily Mean Temperature, 0)

**Cooling Degree Days:**

CDD = max(Daily Mean Temperature − 65°F, 0)

These indicators help describe weather-related heating and cooling demand.

## 5. Geographic Processing

County-level observations are associated with U.S. county geographic boundaries.

The processing workflow includes:

1. Retrieve NOAA county-level climate data.
2. Organize observations by geographic identifier.
3. Match records to county boundaries.
4. Calculate HDD and CDD values.
5. Organize processed records into structured JSON.
6. Render county-level information through the interactive map.

## 6. Current Dataset

The current preliminary October 2026 county dataset contains 3,107 county records.

The dataset includes observations through October 25, 2026.

**Important:** This is a historical preliminary dataset snapshot, not a continuously updated live county feed.

## 7. Data Quality and Limitations

County observations may be affected by:
- Preliminary data revisions
- Missing measurements
- Reporting delays
- Geographic interpolation
- Differences between county averages and individual weather station measurements

County-level values should not be interpreted as exact measurements at every location within a county.

## 8. Dashboard Integration

The county intelligence system is displayed through an interactive map with selectable weather layers and observation dates.

Dashboard:

https://gtvegas11-png.github.io/meteorfocus/

## 9. Future Development

Potential improvements include:
- Expanded historical county coverage
- Additional observation months
- Improved Alaska and Hawaii coverage
- Temperature anomaly layers
- Regional heating and cooling demand comparisons
- Historical county trend analysis