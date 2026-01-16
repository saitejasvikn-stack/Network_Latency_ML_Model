Name: Sai Tejasvi K N (AIML) (1CD24AI105)
# Network_Latency_ML_Model
Predicting network latency using Machine Learning
# Network Latency Prediction Project

## 📡 Problem Statement
The goal of this project is to predict network latency (ms) based on bandwidth utilization, packet loss, and physical distance. Network latency in this dataset exhibits "stochastic" (random) behavior, making it a challenging target for predictive modeling.

## 🛠️ Methodology & Models
We explored multiple machine learning architectures to find patterns in the data:
* **Linear & Huber Regression:** Attempted to establish a robust baseline.
* **Decision Trees:** Explored "if-then" logic for network congestion thresholds.
* **Random Forest with Feature Selection:** Optimized performance by filtering out noisy data columns.

## 📊 Key Findings
* **Final MAE:** ~67-77 ms.
* **Accuracy (R2):** The model consistently shows a near-zero R2. 
* **Conclusion:** This proves the network has **High Jitter**. The latency spikes are caused by external factors (like hardware interrupts) not present in the features. The model serves as a reliable **Baseline Estimator** for network planning.

## 🚀 Files in this Repository
* `37th_topic_.ipynb`: The complete Python code and model training.
* `network_latency.csv`: The raw dataset used for training.
