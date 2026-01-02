# Probabilistic Deep Learning Model for Cyclone Detection using LST & FNN

This repository contains an end-to-end machine learning framework for **cyclone detection in the Sundarbans region** using **satellite-derived Land Surface Temperature (LST)** data and a **Feed-Forward Neural Network (FNN)**.  
The project leverages multi-year MODIS LST data to identify temperature anomalies associated with cyclonic events and classify cyclone-affected periods with high reliability.

---

## 📌 Project Overview

Cyclones pose a severe threat to the Sundarbans ecosystem and surrounding communities. Traditional forecasting systems often struggle with localized, data-constrained regions.  
This project proposes a **remote sensing + deep learning–based approach** that:

- Uses **MODIS MOD11A2 daytime LST (1 km resolution)** data  
- Extracts **temporal and anomaly-based features**
- Applies a **Feed-Forward Neural Network** for cyclone vs seasonal classification
- Achieves **75% classification accuracy**, outperforming baseline models such as XGBoost

---

## 🛰️ Data Source

- **Dataset:** MODIS/006/MOD11A2 (Daytime LST)
- **Platform:** Google Earth Engine (GEE)
- **Spatial Resolution:** 1 km
- **Temporal Resolution:** 8-day composites
- **Study Period:** 2016 – 2024
- **Region of Interest:** Sundarbans (India)

---

## ⚙️ Methodology

### 1. Data Extraction
- Sundarbans region defined using FAO GAUL boundaries and a custom bounding box
- Mean LST values extracted for each 8-day interval

### 2. Feature Engineering
- Monthly LST aggregation
- Differential features:
  - ΔLST (Pre → During Cyclone)
  - ΔLST (During → Post Cyclone)
- Seasonal encoding using sine and cosine transformations
- Binary labeling of cyclonic vs seasonal months

### 3. Data Preprocessing
- Z-score normalization
- Train–test split: **70% / 30%**

---

## 🧠 Model Architecture

**Feed-Forward Neural Network (FNN)**

- Input Features:
  - ΔLST(pre, during)
  - ΔLST(during, post)
  - sin(month), cos(month)
- Architecture:
  - Dense(32, ReLU) → Dropout(0.2)
  - Dense(16, ReLU) → Dropout(0.1)
  - Dense(8, ReLU)
  - Dense(1, Sigmoid)
- Loss Function: Binary Cross-Entropy
- Optimizer: Adam
- Epochs: 250
- Batch Size: 4

---

## 📊 Results

| Model     | Accuracy |
|----------|----------|
| XGBoost  | 67%      |
| **FNN**  | **75%**  |

Key observations:
- High recall for cyclone-affected periods
- Effective detection of nonlinear temperature anomalies
- Robust performance despite limited data availability

---

## 📈 Visualizations

The project includes:
- Training vs Validation Loss curves
- Training vs Validation Accuracy plots
- Confusion Matrix
- Monthly Cyclone Probability Predictions

---

## 🔮 Future Work

- Integrate additional meteorological variables (humidity, wind speed, pressure)
- Apply ensemble learning techniques
- Extend the framework to other coastal regions
- Incorporate NDVI/NDWI and multi-source satellite indicators
- Develop a real-time cyclone monitoring dashboard using satellite APIs

---

## 🛠️ Tech Stack

- Python
- Google Earth Engine
- NumPy, Pandas
- Scikit-learn
- TensorFlow / Keras
- Matplotlib, Seaborn

---

## 👤 Author

**Soumarya Pal**

---

## 📄 License

This project is intended for **academic and research purposes**.  
Feel free to fork, reference, or extend with proper attribution.

