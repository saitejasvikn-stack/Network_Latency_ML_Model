# Network Latency Prediction

**Predicting stochastic network latency using machine learning**

A comprehensive machine learning project that analyzes whether traditional network metrics (bandwidth utilization, packet loss, distance, routing hops, etc.) can accurately predict latency (lag) or if the data is dominated by random **jitter**.

---

## 📌 Project Overview

In modern networks, latency is often unpredictable due to stochastic factors (jitter, hardware interrupts, background traffic, etc.). This project builds and evaluates multiple ML models to determine whether latency can be forecasted from physical and traffic-related features.

**Key Finding**: The dataset is **highly stochastic**. Traditional regression models achieve negative or near-zero R² scores, indicating that latency is mostly driven by noise rather than the provided features. However, the models still provide reliable **baseline estimates** useful for network planning.

---

## 📊 Dataset

- **File**: `network_latency.csv`
- **Records**: 1,000
- **Target Variable**: `latency_ms` (continuous)
- **Key Features**:
  - `bandwidth_utilization_percent`
  - `packet_loss_percent`
  - `distance_km`
  - `routing_hops`
  - `congestion_index` (engineered: bandwidth × packet loss)
  - Additional features: `network_type`, `protocol`, `time_of_day`, `hardware_age_years`, `security_overhead`, `data_packet_size_bytes`, `network_traffic_type`, `wireless_signal_strength`

**Data Quality**: Handled missing values by dropping NaNs and cleaned column names.

---

## 🛠️ Preprocessing & Feature Engineering

- Dropped rows with missing values
- Created **congestion_index** feature
- Applied **StandardScaler** / **RobustScaler**
- Polynomial feature expansion (degree 2)
- Automated feature selection using `SelectKBest(f_regression)`
- Outlier mitigation using quantile clipping and Huber loss
- Log transformation on target (`np.log1p`) to handle exponential spikes

---

## 🤖 Models Evaluated

| Model                          | Type                  | R² Score     | MAE (ms) | Notes |
|-------------------------------|-----------------------|--------------|----------|-------|
| Linear / Huber Regressor      | Robust Linear         | Negative     | ~69      | Outlier-resistant |
| Random Forest                 | Ensemble              | Negative     | ~75      | With log transform |
| Gradient Boosting             | Sequential Boosting   | Negative     | ~80      | Learns from errors |
| K-Nearest Neighbors           | Instance-based        | Negative     | ~65      | Good for pattern matching |
| Polynomial Extra Trees        | Ensemble              | Negative     | ~73      | Interaction terms |
| Stacking Regressor            | Meta-ensemble         | -0.02        | ~67      | Best overall |
| **Feature-Selected RF**       | **Final Model**       | **+0.0112**  | **71.79**| Best result |

**Best Model**: Feature-Selected Random Forest Pipeline (R² = +0.0112, MAE ≈ 72 ms)

---

## 📈 Results & Interpretation

- All high-complexity models showed **negative or near-zero R²**, confirming the data is **stochastic**.
- Mean Absolute Error stabilized between **65–80 ms** across experiments.
- Top predictive signals identified: `bandwidth_utilization_percent`, `distance_km`, `routing_hops`.
- **Scientific Conclusion**: Latency is primarily governed by random jitter not captured by the given features.

Despite low R², the models provide **practical baseline latency estimates** (e.g., ~140 ms under high-load scenarios), which are useful for worst-case network planning.

---

## 🚀 How to Run

1. Place `network_latency.csv` in the same folder as the notebook.
2. Open `network_latency_prediction.ipynb` ... in Google Colab / Jupyter.
3. Run cells sequentially (the notebook is self-contained).
4. Final model is in the last section: **Feature-Selected Random Forest Pipeline**.

---

## 📋 Future Scope

- Add contextual features: `protocol_type` (TCP/UDP), `router_cpu_load`, `time_of_day` (peak hours), `congestion_level`.
- Shift from regression → **classification** (Low / Medium / High latency).
- Incorporate time-series models if sequential data becomes available.
- Experiment with deep learning (LSTM/Transformer) for temporal patterns.

---

## 🧪 Technologies Used

- Python 3
- pandas, numpy
- scikit-learn (modeling & preprocessing)
- matplotlib + seaborn (visualization)
- Google Colab

---

**Project Status**: Completed (Exploratory Analysis + Model Benchmarking)

**Author**: SaiTejasvi  
**Date**: April 2026

---
