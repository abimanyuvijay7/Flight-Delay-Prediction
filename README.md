# Flight Delay Prediction Using Weather and Holiday Data

This project predicts **U.S. flight delays** using flight performance, weather, and holiday data for 2024.  
It integrates multiple large datasets and APIs to build an interpretable and practical machine learning model for airline operations.

---

## Project Overview

Flight delays are costly and disruptive to airlines and passengers alike.  
This project was designed to help the **Operations and Scheduling team** of a commercial airline proactively predict delays and understand their key drivers.

**Objective:**
- Predict whether a flight will be delayed (>15 minutes) using historical data.
- Identify key factors influencing delays (e.g., weather, time, carrier, holidays).
- Support proactive operational decision-making and scheduling optimization.

---

## Data Sources

| Source | Description |
|--------|-------------|
| **Bureau of Transportation Statistics (BTS)** | U.S. flight performance data for 2024 (8M+ records, 79 columns) |
| **Meteostat API** | Historical weather data (departure & arrival airports) |
| **OurAirports Dataset** | Geographical coordinates of U.S. airports |
| **Calendarific API** | Federal and state holiday information |

Each dataset was merged using flight date (`FL_DATE`) and airport codes (`ORIGIN`, `DEST`) to create a unified dataset of **8 million rows × 106 columns**.

---

## Data Cleaning & Feature Engineering

### 1. Preprocessing
- Dropped rows with missing `DEP_TIME` or `ARR_TIME`.
- Converted timestamps to datetime for delay calculation.
- Filled missing categorical features with placeholders (`Unknown`, `No Storm`, etc.).
- Validated final dataset shape and data consistency.

### 2. Feature Engineering
- Created descriptive weather flags:  
  `weather_type`, `temp_class`, `storm_risk`, `extreme_weather`
- One-hot encoded categorical variables (airlines, airports, weather conditions).
- Mapped holiday importance to each date using Calendarific API.

### 3. Integration
- Weather merged twice: once for **departure**, once for **arrival** airports.
- Final dataset exported as `full_dataset.csv` (≈8M rows, 106 columns).

---

## Modeling

Three machine learning algorithms were tested:

| Model | Accuracy | Recall | AUC | F1-Score |
|--------|-----------|--------|-----|-----------|
| Logistic Regression | 0.61 | 0.57 | 0.63 | 0.38 |
| Random Forest | 0.65 | 0.59 | 0.67 | 0.40 |
| **XGBoost (Final Model)** | **0.65** | **0.63** | **0.68** | **0.40** |

**Final Model:**  
XGBoost with threshold tuning (optimized for recall) → *best model for operational deployment*.

---

## Key Findings

1. **Weather is the strongest predictor**  
   - Departure weather (`dep_weather_type_Rain`, `dep_weather_type_Snow`) strongly influences delays.  
   - Arrival weather contributes less but remains relevant.

2. **Carrier-specific performance**  
   - Airlines like **AA, DL, WN, F9, YX** show higher delay tendencies.  

3. **Temporal patterns**  
   - Time of day and month moderately affect delay probabilities.  
   - Federal holidays cause slight but measurable spikes in delays.

4. **Threshold tuning prioritizes recall**  
   - Ensures the model flags most real delays, ideal for risk-averse operations.

---

## Techniques & Tools

- **APIs Used:** Meteostat, Calendarific, API Ninjas (Airports)
- **Libraries:** pandas, numpy, scikit-learn, xgboost, matplotlib, seaborn
- **Environment:** Jupyter Notebook
- **Encoding:** One-hot encoding for categorical features
- **Validation:** 80-20 train-test split with recall and AUC emphasis

---

## Business Application

Integrating this model into airline scheduling systems can:
- Flag high-risk flights in advance  
- Allow better **crew, gate, and aircraft** allocation  
- Reduce cascading delays and operational costs  
- Support live dashboards for delay monitoring and alerts

---
