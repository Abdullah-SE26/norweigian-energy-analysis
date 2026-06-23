# Norwegian Electricity Production and Consumption Analytics (2020–2025)

## Project Overview

This project analyzes six years of hourly electricity production and consumption data in Norway from 2020 to 2025. The objective is to investigate long-term trends, seasonal demand patterns, and operational characteristics of the Norwegian energy sector while demonstrating a complete data analytics workflow.

The project follows a structured analytical process consisting of:

1. **Data Quality Assessment**
   - Assess the structure, completeness, and integrity of the raw data.
   - Identify missing values, duplicate records, data type issues, and potential anomalies.

2. **Data Cleaning & Preparation**
   - Resolve data quality issues identified during the assessment phase.
   - Standardize timestamps and validate chronological continuity.
   - Create a clean analytical dataset suitable for further analysis.

3. **Exploratory Data Analysis (EDA)**
   - Examine production and consumption trends over time.
   - Investigate seasonal and yearly patterns.
   - Identify peak demand periods and generation behavior.
   - Generate visualizations and business insights.

---

## Dataset Information

### Source

- Statnett (Norwegian Transmission System Operator)

### Dataset Characteristics

- Time Period: January 2020 – December 2025
- Frequency: Hourly
- Total Observations: 52,613
- Variables: Production, Consumption, Timestamp

### Variables

| Column      | Description                                    |
| ----------- | ---------------------------------------------- |
| Time(Local) | Local timestamp of the observation             |
| Production  | Total electricity production                   |
| Consumption | Total electricity consumption                  |
| source_file | Original source file used during consolidation |

---

# Phase 1: Data Quality Assessment

## Assessment Process

The following checks were performed:

- Dataset dimensions (`shape`)
- Data types (`info`, `dtypes`)
- Missing value analysis
- Duplicate record analysis
- Summary statistics
- Timestamp range validation
- Timestamp uniqueness checks
- Distribution analysis

---

## Key Findings

### Data Completeness

- No missing values were identified in any column.
- Production and Consumption were correctly interpreted as numerical variables.
- Summary statistics indicated no major structural issues following dataset consolidation.

### Timestamp Validation

The timestamp uniqueness check revealed:

| Metric            | Value  |
| ----------------- | ------ |
| Total Rows        | 52,613 |
| Unique Timestamps | 52,608 |

This indicated the presence of five duplicated timestamps.

### Duplicate Timestamp Investigation

Further investigation revealed that duplicate timestamps occurred consistently at annual file boundaries:

- 31.12.2020 23:00:00 +01:00
- 31.12.2021 23:00:00 +01:00
- 31.12.2022 23:00:00 +01:00
- 31.12.2023 23:00:00 +01:00
- 31.12.2024 23:00:00 +01:00

Inspection of the source files showed that the final timestamp from one year was repeated as the first record of the following year's file.

Although the timestamps were identical, the associated Production and Consumption values differed slightly. This suggests that the overlap originated from the source data itself and may represent revised observations included in subsequent annual files.

### Assessment Conclusion

The dataset was found to be largely complete and structurally consistent. The primary data quality issue identified was the presence of overlapping timestamps at annual file boundaries.

These overlapping records require a business rule during the cleaning phase to determine which observation should be retained in the final dataset.

---

The Time(Local) column was successfully converted from an object data type to a timezone-aware datetime format. Due to daylight-saving time transitions in Norway, the dataset contained mixed UTC offsets (+01:00 and +02:00). Converting the timestamps to UTC provided a consistent datetime representation for subsequent validation and analysis.

---

## Phase 2: Data Cleaning & Preparation

### Cleaning Process

The following operations were performed on the merged raw dataset:

* Parsed the `Time(Local)` column into a dedicated `Local_DateTime` field.
* Extracted timezone information into a separate `UTC_Offset` column.
* Converted `Local_DateTime` to a datetime data type using `pandas.to_datetime()`.
* Reorganized columns to improve readability and maintain a logical structure.
* Investigated duplicate timestamps using `Local_DateTime` and `UTC_Offset` as composite keys.
* Identified overlapping records at annual file boundaries.
* Removed duplicate overlap records while retaining the latest observation from the subsequent annual source file.
* Reset the index and validated the final dataset structure.

### Data Quality Results

| Metric                                                     | Value  |
| ---------------------------------------------------------- | ------ |
| Initial Dataset Size                                       | 52,613 |
| Duplicate Records Removed                                  | 5      |
| Final Dataset Size                                         | 52,608 |
| Missing Values                                             | 0      |
| Duplicate Composite Keys (`Local_DateTime` + `UTC_Offset`) | 0      |

### Temporal Validation

Additional validation identified expected daylight-saving-time (DST) transitions within the dataset:

* Six duplicated local timestamps occurred during autumn clock changes when the 02:00 hour appeared twice.
* Six two-hour intervals occurred during spring clock changes when the 02:00 hour was skipped.
* One isolated missing hourly observation was identified on **21 November 2024 at 14:00**, originating from the source data.

These observations were retained to preserve the integrity of the original dataset.

| Metric             | Value               |
| ------------------ | ------------------- |
| Dataset Start      | 2019-12-31 23:00:00 |
| Dataset End        | 2025-12-31 23:00:00 |
| Time Span          | 6 Years             |
| Final Record Count | 52,608              |

### Output

The cleaned dataset was exported to:

`data/processed/clean_energy_data.csv`

This dataset serves as the foundation for the exploratory data analysis phase, where production and consumption trends, seasonal patterns, peak demand periods, and long-term developments in Norway's electricity sector will be investigated.
