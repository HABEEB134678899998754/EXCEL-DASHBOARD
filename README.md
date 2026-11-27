# EXCEL-DASHBOARD
# Weather 2025 – Cleaned Data & Excel Dashboard

An Excel workbook that cleans daily 2025 weather records for three cities (Lagos, Abuja and Tallahassee) and presents them in an interactive, formula-driven dashboard.

![Weather Dashboard 2025 – Excel](images/weather_dashboard.png)

*Image of the `Dashboard` sheet with the city filter set to **All**. Keep the `images/` folder next to this README so the picture displays.*

## Files

| File | Purpose |
|---|---|
| `Weather_2025_Dashboard.xlsx` | Main deliverable: dashboard, calculation sheet, cleaned data and cleaning log |
| `Weather_2025_Cleaned.xlsx` / `.csv` | Cleaned data only, for loading into Power BI, Python or other tools |
| `images/weather_dashboard.png` | Image of the dashboard shown above |

## Workbook structure

| Sheet | What it contains |
|---|---|
| **Dashboard** | Title banner, city selector, six KPI cards, four charts and a highlights table |
| **Monthly_Summary** | Calculation sheet that feeds the charts: 12 monthly rows for the selected city and a full-year comparison of the three cities (do not edit) |
| **Weather** | The cleaned data as an Excel table named `Weather` (1,095 rows) |
| **Cleaning_Log** | Every check, change and note from the cleaning process |

## Source data

`weather_2025.csv`: **1,095 rows × 6 columns**, one record per city per day for 1 Jan – 31 Dec 2025.

| Original column | Meaning |
|---|---|
| `date` | Day of the reading |
| `city` | Lagos, Abuja or Tallahassee (365 rows each) |
| `temp_c` | Daily temperature (°C) |
| `rainfall_mm` | Daily rainfall (mm) |
| `humidity_pct` | Humidity (%) |
| `month` | Month number |

## Data cleaning

| Check | Result |
|---|---|
| Exact duplicate rows | **None** (0 removed) |
| Duplicate date + city pairs | **None**: every city has exactly one record per day |
| Duplicates after trimming spaces and ignoring case | **None** |
| Missing values, blanks, stray whitespace | **None** |
| Date coverage | Complete: 365 days for each city, no gaps, sorted |
| Value ranges | Valid: rainfall ≥ 0, humidity 49–100%, temperature 10.7–31.8 °C |
| `month` column vs date | Matches in all 1,095 rows |

**On duplicates:** 51 rows share identical temperature, rainfall and humidity readings with *another day* in the same city. These were reviewed and **kept**. They are weeks apart (only one pair falls on adjacent days) and are mostly dry days with one-decimal readings, so they are coincidences rather than repeated records. Removing them would delete real observations.

**Changes made**
* Converted `date` from text to a true Date type.
* Renamed columns for clarity: `Date`, `City`, `Month`, `Temp_C`, `Rainfall_mm`, `Humidity_Pct`.
* Added `Country`, `Month_Name`, `Quarter` and `Rainy_Day_Flag` (1 when rainfall is at least 1 mm).

**Worth knowing:** 44 Lagos days read exactly 100% humidity, which looks like a cap in the source data. They are kept as supplied.

## Dashboard guide

**City filter.** Pick **All**, **Lagos**, **Abuja** or **Tallahassee** from the yellow cell (`C4`). Every card and the first three charts update instantly.

**KPI cards**

| Card | How it is calculated |
|---|---|
| Avg Temperature | Average of daily temperature |
| Annual Rainfall | Total rainfall for the year (average per city when *All* is selected) |
| Rainy Days | Days with at least 1 mm of rain (average per city when *All* is selected) |
| Avg Humidity | Average of daily humidity |
| Hottest Day | Highest daily temperature |
| Heaviest Rain Day | Highest daily rainfall |

**Charts**

| Chart | Type | Responds to city filter? |
|---|---|---|
| Average temperature by month | Line | Yes |
| Rainfall by month | Column | Yes |
| Average humidity by month | Line | Yes |
| Rainy days by city | Column with labels | No, always compares all three cities |

**Highlights table.** Four formula-driven statements (hottest city, wettest city, most rainy days, most humid city) based on the full year for all cities.

All figures are live Excel formulas (`AVERAGEIFS`, `SUMIFS`, `COUNTIFS`, `MAXIFS`, `INDEX/MATCH`) that read the `Weather` sheet, so editing or appending data updates the dashboard.

## Key findings (full year)

| | Lagos | Abuja | Tallahassee |
|---|---|---|---|
| Average temperature | 27.5 °C | 25.9 °C | 20.4 °C |
| Total rainfall | 1,513 mm | 1,117 mm | 1,417 mm |
| Rainy days | 87 | 92 | 139 |
| Average humidity | 85.1% | 66.3% | 81.2% |
| Heaviest rain day | 62.9 mm | 55.3 mm | 50.1 mm |

* **Lagos** is the hottest, wettest and most humid city, with its peak rainfall in June (448 mm) and a dry November (0 mm).
* **Abuja** has the most seasonal rainfall: about 81% falls between June and September, and humidity (66%) is the lowest of the three.
* **Tallahassee** rains most often (139 days) but in lighter amounts, and has the widest temperature swing: from 12.9 °C in January to 27.8 °C in July.
* **Rainfall peaks mid-year in all three cities** (June in Lagos, July in Abuja and Tallahassee), and 64–81% of each city's rain falls between June and September.

## Using the workbook

1. Open `Weather_2025_Dashboard.xlsx` and go to the **Dashboard** sheet.
2. Change the yellow city cell to explore each city.
3. To refresh with new data, paste rows into the `Weather` table and keep the column order (`Date`, `City`, `Country`, `Month`, `Month_Name`, `Quarter`, `Temp_C`, `Rainfall_mm`, `Humidity_Pct`, `Rainy_Day_Flag`). The formulas read rows 2–1096, so extend those ranges if you add more.
4. **Excel 2019 or newer** is needed for the `MAXIFS` function used by the *Hottest Day* and *Heaviest Rain Day* cards and the comparison table.

## Notes and assumptions

* A "rainy day" is defined as at least 1 mm of rain, the common meteorological convention. Change the `Rainy_Day_Flag` rule if you prefer another threshold.
* When *All* is selected, rainfall totals and rainy days are averaged per city so that they are comparable with the single-city view.
* The formulas were checked against an independent calculation in Python and return zero errors.# Weather 2025 – Cleaned Data & Excel Dashboard

An Excel workbook that cleans daily 2025 weather records for three cities (Lagos, Abuja and Tallahassee) and presents them in an interactive, formula-driven dashboard.

![Weather Dashboard 2025 – Excel](images/weather_dashboard.png)

*Image of the `Dashboard` sheet with the city filter set to **All**. Keep the `images/` folder next to this README so the picture displays.*

## Files

| File | Purpose |
|---|---|
| `Weather_2025_Dashboard.xlsx` | Main deliverable: dashboard, calculation sheet, cleaned data and cleaning log |
| `Weather_2025_Cleaned.xlsx` / `.csv` | Cleaned data only, for loading into Power BI, Python or other tools |
| `images/weather_dashboard.png` | Image of the dashboard shown above |

## Workbook structure

| Sheet | What it contains |
|---|---|
| **Dashboard** | Title banner, city selector, six KPI cards, four charts and a highlights table |
| **Monthly_Summary** | Calculation sheet that feeds the charts: 12 monthly rows for the selected city and a full-year comparison of the three cities (do not edit) |
| **Weather** | The cleaned data as an Excel table named `Weather` (1,095 rows) |
| **Cleaning_Log** | Every check, change and note from the cleaning process |

## Source data

`weather_2025.csv`: **1,095 rows × 6 columns**, one record per city per day for 1 Jan – 31 Dec 2025.

| Original column | Meaning |
|---|---|
| `date` | Day of the reading |
| `city` | Lagos, Abuja or Tallahassee (365 rows each) |
| `temp_c` | Daily temperature (°C) |
| `rainfall_mm` | Daily rainfall (mm) |
| `humidity_pct` | Humidity (%) |
| `month` | Month number |

## Data cleaning

| Check | Result |
|---|---|
| Exact duplicate rows | **None** (0 removed) |
| Duplicate date + city pairs | **None**: every city has exactly one record per day |
| Duplicates after trimming spaces and ignoring case | **None** |
| Missing values, blanks, stray whitespace | **None** |
| Date coverage | Complete: 365 days for each city, no gaps, sorted |
| Value ranges | Valid: rainfall ≥ 0, humidity 49–100%, temperature 10.7–31.8 °C |
| `month` column vs date | Matches in all 1,095 rows |

**On duplicates:** 51 rows share identical temperature, rainfall and humidity readings with *another day* in the same city. These were reviewed and **kept**. They are weeks apart (only one pair falls on adjacent days) and are mostly dry days with one-decimal readings, so they are coincidences rather than repeated records. Removing them would delete real observations.

**Changes made**
* Converted `date` from text to a true Date type.
* Renamed columns for clarity: `Date`, `City`, `Month`, `Temp_C`, `Rainfall_mm`, `Humidity_Pct`.
* Added `Country`, `Month_Name`, `Quarter` and `Rainy_Day_Flag` (1 when rainfall is at least 1 mm).

**Worth knowing:** 44 Lagos days read exactly 100% humidity, which looks like a cap in the source data. They are kept as supplied.

## Dashboard guide

**City filter.** Pick **All**, **Lagos**, **Abuja** or **Tallahassee** from the yellow cell (`C4`). Every card and the first three charts update instantly.

**KPI cards**

| Card | How it is calculated |
|---|---|
| Avg Temperature | Average of daily temperature |
| Annual Rainfall | Total rainfall for the year (average per city when *All* is selected) |
| Rainy Days | Days with at least 1 mm of rain (average per city when *All* is selected) |
| Avg Humidity | Average of daily humidity |
| Hottest Day | Highest daily temperature |
| Heaviest Rain Day | Highest daily rainfall |

**Charts**

| Chart | Type | Responds to city filter? |
|---|---|---|
| Average temperature by month | Line | Yes |
| Rainfall by month | Column | Yes |
| Average humidity by month | Line | Yes |
| Rainy days by city | Column with labels | No, always compares all three cities |

**Highlights table.** Four formula-driven statements (hottest city, wettest city, most rainy days, most humid city) based on the full year for all cities.

All figures are live Excel formulas (`AVERAGEIFS`, `SUMIFS`, `COUNTIFS`, `MAXIFS`, `INDEX/MATCH`) that read the `Weather` sheet, so editing or appending data updates the dashboard.

## Key findings (full year)

| | Lagos | Abuja | Tallahassee |
|---|---|---|---|
| Average temperature | 27.5 °C | 25.9 °C | 20.4 °C |
| Total rainfall | 1,513 mm | 1,117 mm | 1,417 mm |
| Rainy days | 87 | 92 | 139 |
| Average humidity | 85.1% | 66.3% | 81.2% |
| Heaviest rain day | 62.9 mm | 55.3 mm | 50.1 mm |

* **Lagos** is the hottest, wettest and most humid city, with its peak rainfall in June (448 mm) and a dry November (0 mm).
* **Abuja** has the most seasonal rainfall: about 81% falls between June and September, and humidity (66%) is the lowest of the three.
* **Tallahassee** rains most often (139 days) but in lighter amounts, and has the widest temperature swing: from 12.9 °C in January to 27.8 °C in July.
* **Rainfall peaks mid-year in all three cities** (June in Lagos, July in Abuja and Tallahassee), and 64–81% of each city's rain falls between June and September.

## Using the workbook

1. Open `Weather_2025_Dashboard.xlsx` and go to the **Dashboard** sheet.
2. Change the yellow city cell to explore each city.
3. To refresh with new data, paste rows into the `Weather` table and keep the column order (`Date`, `City`, `Country`, `Month`, `Month_Name`, `Quarter`, `Temp_C`, `Rainfall_mm`, `Humidity_Pct`, `Rainy_Day_Flag`). The formulas read rows 2–1096, so extend those ranges if you add more.
4. **Excel 2019 or newer** is needed for the `MAXIFS` function used by the *Hottest Day* and *Heaviest Rain Day* cards and the comparison table.

## Notes and assumptions

* A "rainy day" is defined as at least 1 mm of rain, the common meteorological convention. Change the `Rainy_Day_Flag` rule if you prefer another threshold.
* When *All* is selected, rainfall totals and rainy days are averaged per city so that they are comparable with the single-city view.
* The formulas were checked against an independent calculation in Python and return zero errors.
