# Data Cleaning Report

## 1. Overview

Data cleaning was performed on the F1 race results datasets:

- Training: 5,517 records.
- Validation: 919 records.
- Testing: 480 records.

All operations were performed on separate working copies. The original raw datasets remained unchanged.

## 2. Target and Features

Two supervised learning tasks were defined:

**Classification**
- Target: `classificationTarget`
- Classes: `Classified` and `Not Classified`.
- Derived from the availability of `positionNumber`.

**Regression**
- Target: `positionNumber`.
- Applied only to records with a valid finishing position.

Candidate pre-race features include year, round, qualifying position, and grid position.

## 3. Missing Values

Missing values were inspected across all datasets.

Key decisions:
- Missing `positionNumber` values were retained because they define the `Not Classified` class.
- Missing qualifying and grid positions were retained without imputation.
- Post-race missing values were not imputed.
- No records were removed because of missing values.

## 4. Duplicate Detection

No exact duplicate rows were found.

| Dataset | Duplicate Rows |
|---|---:|
| Training | 0 |
| Validation | 0 |
| Testing | 0 |

## 5. Data Types and Invalid Values

The following inconsistencies were identified and corrected:

- `interval`: standardized to numeric values across all datasets.
- `fastestLap`: standardized to Boolean.
- `driverOfTheDay`: standardized to Boolean.

Five Training `interval` values were originally stored in minutes-and-seconds format. They were converted correctly into seconds.

No negative values were found in the inspected numeric columns.

Zero values in `pitStops` were retained. Zero values in `laps` were also retained pending contextual interpretation.

## 6. Outlier Detection

The IQR method was used to identify potential outliers.

Outliers were detected in:
- `laps`
- `timeMillis`
- `points`
- `pitStops`
- `interval`

No IQR outliers were detected in:
- `qualificationPositionNumber`
- `gridPositionNumber`

All detected outliers were retained because they may represent valid race conditions and outcomes.

No capping, transformation, or removal was applied.

## 7. Final Verification

| Check | Training | Validation | Testing |
|---|---:|---:|---:|
| Records | 5,517 | 919 | 480 |
| Records removed | 0 | 0 | 0 |
| Duplicate rows | 0 | 0 | 0 |
| New missing values | 0 | 0 | 0 |
| Data types standardized | Yes | Yes | Yes |

The classification target was added as an additional column, increasing the number of columns from 34 to 35.

Total missing-value counts remained unchanged after cleaning.

## 8. Conclusion

The datasets were inspected and prepared while preserving all original records.

The cleaning process focused on:
- Target and feature definition.
- Missing-value analysis.
- Duplicate detection.
- Data type standardization.
- Invalid-value inspection.
- Outlier detection and evaluation.
- Before-and-after verification.

The cleaned working datasets are ready for the next project stage: Exploratory Data Analysis (EDA).
