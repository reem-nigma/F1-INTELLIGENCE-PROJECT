# F1 Intelligence Project
## Problem Definition & Data Understanding

### 1. Project Overview

The F1 Intelligence Project uses historical Formula 1 data to analyze race outcomes and develop machine learning models for predicting driver performance.

The project focuses on predicting race results using information available before the race starts.

### 2. Problem Statement

Formula 1 race outcomes are influenced by several factors, including driver performance, constructor performance, qualifying results, starting grid positions, and circuit characteristics.

Analyzing historical data can help identify patterns associated with race outcomes and support data-driven performance analysis.

### 3. Project Objectives

- Analyze historical Formula 1 race data.
- Identify factors associated with race outcomes.
- Predict whether a driver will be classified or not classified.
- Predict the finishing position of classified drivers.
- Evaluate the developed models using separate validation and testing datasets.

### 4. Intended Users

- Formula 1 teams and performance analysts.
- Motorsport data analysts and researchers.
- Formula 1 enthusiasts interested in data-driven analysis.

### 5. Machine Learning Tasks

The project includes two supervised learning tasks:

**Classification**

Predict whether a driver will be classified or not classified.

The target is derived from `positionNumber`:
- Classified: A valid finishing position is available.
- Not Classified: No valid finishing position is available.

**Regression**

Predict the finishing position of drivers classified in the race, using `positionNumber` as the target.

### 6. Prediction Scenario

The intended prediction time is before the race starts. Therefore, model inputs must contain only information available at that point in time.

Post-race information must be excluded to prevent data leakage.

### 7. Dataset Overview

The dataset contains 53 CSV files organized into five groups:

| Dataset Group | Files | Period |
|---|---:|---|
| Training | 10 | 2010–2022 |
| Validation | 10 | 2023–2024 |
| Testing | 10 | 2025 |
| Shared Tables | 9 | Reference data |
| Additional Tables | 14 | Supporting data |
| **Total** | **53** | |

The main `race_results` table contains:

| Dataset | Records | Columns |
|---|---:|---:|
| Training | 5,517 | 34 |
| Validation | 919 | 34 |
| Testing | 480 | 34 |
| **Total** | **6,916** | **34** |

### 8. Dataset Limitations

- Some columns contain missing values.
- Certain fields may differ in meaning or availability across seasons.
- Historical data reflects changes in Formula 1 regulations and race formats.
- Some fields contain information generated during or after races and cannot be used as pre-race features.
- The dataset covers specific seasons and may not represent all future racing conditions.

### 9. Data Understanding Summary

The initial inspection covered:
- Dataset inventory and table structure.
- Column names and data types.
- Dataset dimensions.
- Random record inspection.
- Descriptive statistics and unique values.
- Target distribution across Training, Validation, and Testing.
- Identifier columns and potential data leakage.

The findings from this stage will guide the data cleaning and subsequent machine learning stages.
