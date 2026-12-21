# 4SF25CI067_3A_US_Accidents_PySpark_Analysis
Large-scale US Road Accident Analysis (2016–2023) using PySpark in Databricks, including data cleaning, transformation, quality checks and Parquet storage."
# US Road Accident Analysis Using PySpark

## Project Overview

This project focuses on processing and analyzing a large real-world US Accidents dataset using Apache Spark (PySpark) in Databricks.

The objective is to understand large-scale data processing, perform data quality checks, clean and transform accident data, and store the final processed dataset in Parquet format.

## Dataset Information

- **Dataset:** US Accidents (2016–2023)
- **Source:** [Hugging Face – US Accidents Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- **Original file:** US_Accidents_March23.csv
- **Format:** CSV
- **Original size:** 3,058,183,727 bytes (approximately 2.85 GB)
- **Original records:** 7,728,394
- **Original columns:** 46

The dataset contains accident severity, location, weather conditions, road conditions and timestamps.

## Tools and Technologies

- Python
- Apache Spark (PySpark)
- Databricks
- CSV
- Parquet

## Project Implementation

The following tasks were performed:

1. Dataset acquisition and environment setup.
2. CSV reading using appropriate options and PERMISSIVE mode.
3. Dataset exploration, schema inspection and initial analysis.
4. Corrupted record detection.
5. Schema validation.
6. Data quality checks for null values, duplicates and invalid values.
7. Statistical analysis using `describe()`.
8. Ten meaningful data transformations.
9. Missing value handling using median imputation and categorical replacement.
10. Duplicate checking and removal.
11. Final DataFrame validation and comparison of original and final statistics.
12. Saving the cleaned dataset in Parquet format and verifying the saved output.

## Data Transformations

Ten transformations were implemented:

- Trim extra spaces from City.
- Standardize State values.
- Standardize Wind_Direction.
- Convert temperature from Fahrenheit to Celsius.
- Calculate accident duration in minutes.
- Extract accident year.
- Extract accident month.
- Categorize accident distance.
- Classify accident severity.
- Identify weekend and weekday accidents.

## Data Cleaning and Quality Checks

- Total original null values: 12,840,498.
- Corrupted records detected: 0.
- Exact duplicate records detected: 0.
- Invalid values were checked in severity, geographical coordinates, distance, humidity, wind speed, precipitation and timestamps.
- Columns with very high missing values (`End_Lat` and `End_Lng`) were removed.
- Numerical missing values were handled using median imputation.
- Categorical missing values were replaced with "Unknown" where appropriate.
- Remaining missing values in `Weather_Timestamp` were retained because an accurate replacement could not be determined.

## Final Dataset Results

- Final records: 7,728,394
- Final columns: 51
- Duplicate records: 0
- Remaining missing timestamps: 120,228

## Parquet Storage

The final cleaned DataFrame was saved in Parquet format using the overwrite mode.

The saved Parquet dataset was read back into Spark and its schema and record count were verified.

Parquet was selected because it provides columnar storage, compression, schema preservation and efficient analytical query processing.

## Challenges and Solutions

- **Large dataset processing:** Used Databricks and PySpark to process millions of records.
- **Missing values:** Applied median imputation and categorical replacement based on column types.
- **Data consistency:** Standardized text values and checked invalid data.
- **Storage:** Used Parquet for efficient analytical storage and verified the saved output.

## Conclusion

The US Accidents dataset was successfully processed using PySpark. Data exploration, cleaning, transformations, quality checks and Parquet storage were performed.

The project demonstrates the use of Apache Spark for processing and preparing large-scale real-world datasets for further analysis.

## Repository Contents

- `US_Accidents_Analysis.ipynb` – Complete PySpark notebook.
- `README.md` – Project documentation.
- `screenshots/` – Screenshots of Parquet output and validation results.
