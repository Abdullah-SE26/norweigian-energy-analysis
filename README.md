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

---

# Phase 3: Exploratory Data Analysis (EDA)

## Analytical Dataset Preparation

To support exploratory analysis, several time-based features were derived from the cleaned timestamp data.

The following analytical features were added:

| Feature    | Description                             |
| ---------- | --------------------------------------- |
| Year       | Calendar year of the observation        |
| Month      | Numeric month (1–12)                    |
| Month_Name | Month name extracted from the timestamp |
| Hour       | Hour of day (0–23)                      |

These features enabled yearly, monthly, and hourly aggregations throughout the analysis.

### Analytical Dataset Output

The enriched analytical dataset was exported to:

`data/processed/norway_electricity_enriched.csv`

| Dataset                         | Records |
| ------------------------------- | ------- |
| clean_energy_data.csv           | 52,608  |
| norway_electricity_enriched.csv | 52,608  |

---

## Analysis Objectives

The exploratory analysis was conducted to understand electricity consumption and production behavior across multiple time horizons, including yearly, monthly, and hourly patterns.

The analysis focused on:

* Long-term trends in electricity consumption and production.
* Seasonal demand and generation patterns.
* Daily operational behavior of the electricity system.
* Relationships between consumption and production.
* Variability and distribution of observations across years.

---

## Key Findings

### Seasonal Patterns

The analysis revealed strong seasonal behavior in both electricity consumption and production.

* Electricity consumption and production were highest during the winter months (November–February).
* Both variables declined steadily toward the summer period, reaching their lowest levels around June and July.
* Production consistently exceeded consumption throughout most months, indicating a generally positive supply balance.
* Consumption and production followed highly similar seasonal patterns, suggesting that electricity generation closely responds to changing demand conditions.

### Annual Trends

Yearly analysis showed relatively stable behavior between 2020 and 2024.

* Average annual consumption remained within a relatively narrow range during this period.
* Production consistently remained above consumption from 2020 through 2024.
* A temporary decline was observed in both consumption and production during 2022.
* Production recovered during 2023 and 2024, returning to levels similar to those observed before 2022.

The 2025 data exhibited noticeably different characteristics compared to previous years, including higher consumption levels and lower average production levels. These differences suggest a potential shift in demand and generation behavior that may warrant further investigation.

### Hourly Demand and Generation Behavior

Hourly analysis revealed predictable daily operational patterns.

* Electricity consumption was lowest during the early morning hours.
* Demand increased rapidly after approximately 06:00 and remained elevated throughout daytime and evening periods.
* Production followed a similar pattern and remained above consumption during all hours of the day.
* The highest production levels occurred during periods associated with increased demand, indicating alignment between generation output and consumption requirements.

### Consumption–Production Relationship

Correlation analysis identified a moderate positive relationship between electricity consumption and production.

| Metric                  | Value |
| ----------------------- | ----- |
| Correlation Coefficient | 0.56  |

Key observations include:

* Higher consumption levels were generally associated with higher production levels.
* The relationship suggests that generation responds to changes in demand while also being influenced by additional operational and market factors.
* Scatter plot analysis further confirmed the positive association between the two variables while highlighting the importance of seasonal effects.

### Distribution Analysis

Boxplot analysis demonstrated that both consumption and production exhibit substantial variation throughout each year.

* Consumption distributions remained broadly consistent between 2020 and 2024.
* Production distributions displayed similar variability across most years.
* Several outliers were observed; however, these likely represent genuine operational conditions rather than data quality issues.
* The distribution patterns observed in 2025 differed noticeably from previous years, reinforcing the findings identified in the annual trend analysis.

---

## EDA Conclusion

The exploratory analysis identified strong seasonal and daily patterns in Norway's electricity system. Electricity demand and generation exhibit predictable cyclical behavior, with higher activity during winter months and lower activity during summer months.

From 2020 to 2024, production generally remained above consumption, indicating a stable supply-demand balance. However, the patterns observed during 2025 differ from those seen in previous years, with increased consumption and comparatively lower production levels. These results highlight the importance of continuous monitoring of long-term energy trends and may warrant further investigation into the factors driving these changes.

Overall, the dataset provides valuable insight into the operational characteristics of Norway's electricity sector and demonstrates how temporal analysis can be used to uncover seasonal trends, demand cycles, and relationships between energy generation and consumption.

---

## Visualizations

The following visualizations summarize the key findings from the exploratory data analysis. Together, they illustrate seasonal trends, daily demand cycles, the relationship between electricity consumption and production, and the variability observed across different years.

---

### Monthly Electricity Consumption and Production Trends

![Monthly Electricity Consumption and Production Trends](visuals/avg_consumption_and_production_per_month_line.png)

This visualization highlights the strong seasonal behavior of Norway's electricity system. Both consumption and production peak during the winter months and decline throughout the summer. Production consistently remains above consumption, indicating a positive supply balance throughout the year.

---

### Hourly Electricity Consumption and Production

![Hourly Electricity Consumption and Production](visuals/consumption_and_production_by_hour.png)

The hourly analysis reveals clear daily demand patterns. Electricity consumption is lowest during the early morning hours before increasing rapidly after approximately 06:00 and remaining elevated throughout the daytime and evening. Production closely follows demand while consistently maintaining higher output than consumption.

---

### Relationship Between Electricity Consumption and Production

![Consumption vs Production Scatter Plot](visuals/consumption_and_production_scatterplot.png)

The scatter plot demonstrates a moderate positive relationship between electricity consumption and production. As electricity demand increases, production generally increases as well. The clustering of observations further emphasizes the strong influence of seasonal patterns on the Norwegian electricity system.

---

### Annual Distribution of Electricity Consumption

![Annual Electricity Consumption Distribution](visuals/consumption_per_year_boxplot.png)

The boxplot illustrates the distribution of electricity consumption across each year. Consumption remained relatively consistent between 2020 and 2024, while 2025 exhibited higher median consumption and greater variability compared to previous years.

---

### Annual Distribution of Electricity Production

![Annual Electricity Production Distribution](visuals/production_per_year_boxplot.png)

This visualization shows the yearly distribution of electricity production. Production remained relatively stable from 2020 through 2024, whereas 2025 displayed a lower median production level, reinforcing the differences observed during the annual trend analysis.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Git
* GitHub

---

## Skills Demonstrated

* Data Quality Assessment
* Data Cleaning and Preparation
* Feature Engineering
* Exploratory Data Analysis (EDA)
* Time Series Analysis
* Correlation Analysis
* Statistical Data Analysis
* Data Visualization
* Business Insight Generation
* Git Version Control
* Technical Documentation

---

