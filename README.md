# 🌤️ NumPy Weather Analytics

> Statistical analysis of daily temperature patterns using pure NumPy arrays

[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Data Source](https://img.shields.io/badge/Data-NOAA%20Climate-green?style=flat-square)](https://www.ncdc.noaa.gov/cdo-web/)

---

## 📖 About

Personal data analysis project exploring temperature patterns and climate trends using vectorized NumPy operations. Built without Pandas to master low-level array manipulation and statistical computing.

**Data Source:** NOAA Climate Data Online  
**Scope:** One year of daily temperature readings  
**Tools:** Pure NumPy (no Pandas)

---

## 🗂️ Project Structure

```
numpy-weather-analytics/
├── data/
│   ├── raw/
│   │   └── weather_data.csv
│   └── processed/
│       └── cleaned_data.npy
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_basic_statistics.ipynb
│   ├── 03_moving_averages.ipynb
│   ├── 04_temperature_anomalies.ipynb
│   └── 05_array_manipulations.ipynb
├── src/
│   ├── load_data.py
│   ├── statistics.py
│   ├── moving_averages.py
│   ├── anomalies.py
│   └── visualizations.py
├── outputs/
│   └── figures/
├── requirements.txt
└── README.md
```

---

## 📊 Analysis Components

### **1. Data Loading & Preprocessing**
Clean and prepare raw climate data
- Load CSV data into NumPy arrays (`np.genfromtxt`)
- Handle missing values (-9999, NaN)
- Unit conversion (Fahrenheit ↔ Celsius)
- Data validation and quality checks

### **2. Basic Statistics**
Core statistical measures
- **Descriptive stats**: Mean, median, standard deviation
- **Extreme values**: Hottest and coldest days
- **Daily ranges**: Temperature variability (max - min)
- **Distribution analysis**: Temperature histograms

### **3. Moving Averages**
Trend detection and smoothing
- **7-day moving average**: Weekly temperature patterns
- **30-day moving average**: Monthly climate trends
- **Deviation analysis**: Daily temps vs. moving averages
- **Trend identification**: Heating/cooling periods

### **4. Temperature Anomalies**
Unusual weather event detection
- **Outlier identification**: ±2σ from mean
- **Anomaly frequency**: % of days above/below average
- **Extreme weather days**: Heat waves and cold snaps
- **Statistical significance**: Z-score calculations

### **5. Array Manipulations**
Advanced NumPy techniques
- **Temporal reshaping**: 12 months × days per month arrays
- **Broadcasting operations**: Monthly comparisons
- **Boolean masking**: Complex condition filtering
- **Vectorized computations**: No-loop implementations

---

## 🎯 Key Insights Extracted

### Temperature Patterns
- Annual temperature distribution
- Seasonal variation quantification
- Daily temperature range statistics
- Extreme temperature events

### Trend Analysis
- Long-term temperature trends
- Seasonal cycle identification
- Weather pattern stability

### Anomaly Detection
- Statistical outliers (>2σ)
- Unusual temperature days
- Precipitation-temperature correlations

---

## 🛠️ NumPy Techniques Used

**Array Operations**
- `np.loadtxt()` / `np.genfromtxt()` - CSV loading
- `np.mean()`, `np.median()`, `np.std()` - Statistics
- `np.argmax()`, `np.argmin()` - Extrema finding
- `np.where()` - Conditional operations

**Advanced Methods**
- `np.convolve()` - Moving average calculations
- `np.reshape()` - Array dimension manipulation
- Broadcasting - Efficient element-wise operations
- Boolean indexing - Complex filtering
- Vectorized operations - Loop-free computations

**Missing Data Handling**
- `np.isnan()` - NaN detection
- `np.ma.masked_equal()` - Masked arrays
- Interpolation techniques

---

## 🚀 Setup

### **Prerequisites**
```bash
Python 3.8+
NumPy 1.21+
Matplotlib (for visualizations)
```

### **Installation**
```bash
# Clone the repository
git clone https://github.com/yourusername/numpy-weather-analytics.git
cd numpy-weather-analytics

# Install dependencies
pip install -r requirements.txt
```

### **Data Acquisition**
1. Visit [NOAA Climate Data Online](https://www.ncdc.noaa.gov/cdo-web/)
2. Select your city and date range (1 year)
3. Download CSV with: date, max_temp, min_temp, precipitation
4. Place in `data/raw/weather_data.csv`

**Expected CSV format:**
```
date,max_temp,min_temp,precipitation
2023-01-01,15.5,8.2,0.0
2023-01-02,16.3,9.1,2.5
...
```

---

## 📈 Usage

### **Run Complete Analysis**
```python
import numpy as np
from src.load_data import load_weather_data
from src.statistics import calculate_stats
from src.moving_averages import compute_moving_avg
from src.anomalies import detect_anomalies

# Load data
dates, max_temps, min_temps, precip = load_weather_data('data/raw/weather_data.csv')

# Basic statistics
stats = calculate_stats(max_temps, min_temps)
print(f"Mean max temp: {stats['max_mean']:.2f}°C")

# Moving averages
ma_7day = compute_moving_avg(max_temps, window=7)
ma_30day = compute_moving_avg(max_temps, window=30)

# Detect anomalies
anomalies = detect_anomalies(max_temps, threshold=2.0)
print(f"Anomalous days: {np.sum(anomalies)}")
```

### **Example: Finding Extreme Weather Days**
```python
# Days with temp > 30°C AND precipitation > 0
hot_rainy_days = np.where((max_temps > 30) & (precip > 0))[0]
print(f"Hot rainy days: {len(hot_rainy_days)}")
```

### **Example: Monthly Temperature Analysis**
```python
# Reshape to 12 months (assuming 30 days/month for simplicity)
monthly_temps = max_temps[:360].reshape(12, 30)

# Calculate monthly averages using broadcasting
monthly_avg = np.mean(monthly_temps, axis=1)
print("Monthly averages:", monthly_avg)
```

---

## 📊 Sample Outputs

### Statistical Summary
```
Temperature Statistics (°C)
━━━━━━━━━━━━━━━━━━━━━━━━━━
Max Temperature:
  Mean:     24.3
  Median:   23.8
  Std Dev:  6.7
  Hottest:  38.5 (July 15)
  
Min Temperature:
  Mean:     14.2
  Median:   13.9
  Std Dev:  5.8
  Coldest:  -2.1 (January 8)

Anomalous Days: 18 (4.9%)
```

### Moving Average Insights
- 7-day MA smooths daily volatility
- 30-day MA reveals seasonal trends
- 15 days exceed 7-day MA by >5°C

---

## 💡 Development Notes

**Vectorization Tips**
- Avoid Python loops - use NumPy operations
- Broadcasting eliminates explicit iteration
- Masked arrays handle missing data elegantly

**Performance Considerations**
- `np.convolve()` for efficient moving averages
- Boolean indexing faster than `np.where()` for simple cases
- Pre-allocate arrays when possible

**Common Pitfalls**
- Remember: `np.convolve()` returns `len(A) + len(B) - 1` elements
- Handle edge cases in moving averages (first/last days)
- Watch for integer division when reshaping arrays

---

## 🔬 Future Enhancements

- [ ] Multi-year trend analysis
- [ ] Precipitation pattern correlation
- [ ] Seasonal decomposition
- [ ] Comparative city analysis
- [ ] Climate change trend detection

---

## 📝 License

MIT License

---

## 🙏 Credits

**Data Source:** NOAA National Centers for Environmental Information  
**Inspiration:** Hands-on NumPy learning through real-world climate data
