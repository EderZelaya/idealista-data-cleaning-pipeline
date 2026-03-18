# 🧾 Data Quality Report - Idealista Dataset

##  Initial Overview

- Initial dataset size: 15,335 records
- Final dataset size: 12,745 records
- Records removed: 2,590 (~17%)

---

## Data Issues Identified

### 1. Unrealistic Values
- Properties with price = 0
- Extremely high prices (outliers)
- Surface values above realistic thresholds

### 2. Inconsistent Property Features
- Properties with unrealistic number of rooms or bathrooms

### 3. Incorrect Data Types
- Latitude and longitude stored as strings (comma instead of dot)
- Phone numbers stored as floats

### 4. Missing Data
- `zipCode` and `customZone` contained only missing values

---

## 🛠 Data Cleaning Actions

- Removed records with unrealistic price values
- Filtered surface values outside realistic ranges
- Validated number of rooms and bathrooms
- Converted latitude and longitude to numeric format
- Converted date to datetime format
- Removed empty or irrelevant columns

---

## Result

The dataset is now clean, consistent, and ready for further analysis, including geospatial and market insights.

---

## Notes

Thresholds were defined based on distribution analysis and domain knowledge to ensure realistic real estate data.