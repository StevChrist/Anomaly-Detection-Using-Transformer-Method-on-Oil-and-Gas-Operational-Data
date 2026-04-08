# 📊 Anomaly Detection in Oil & Gas Operational Data using Transformer Models

## 📌 Overview
This repository contains the implementation of my undergraduate thesis titled:

**"Anomaly Detection Using Transformer Methods on Oil & Gas Operational Data"**

This research focuses on detecting anomalies in multivariate time series data using **Transformer-based Deep Learning models**. The approach is **unsupervised**, as the dataset does not contain anomaly labels.

The models evaluated in this study:
- Transformer Autoencoder
- TranAD
- Anomaly Transformer

---

## ⚙️ Methodology
The research pipeline consists of the following stages:

### 1. Data Preprocessing
- Data cleaning (removing invalid values)
- Feature selection
- Time aggregation (median)
- Normalization (StandardScaler)
- Sliding window (window size = 128)

### 2. Modeling
- Transformer Autoencoder (baseline)
- TranAD (dual reconstruction mechanism)
- Anomaly Transformer (attention-based approach)

### 3. Anomaly Scoring
- Reconstruction Error (MSE)
- Dual Reconstruction Difference
- Association Discrepancy

### 4. Thresholding
- Threshold determined using **90th percentile (P90)** from training scores

---

## 🧠 Models Used
| Model | Approach | Key Idea |
|------|--------|--------|
| Transformer Autoencoder | Reconstruction | Learns normal patterns and detects anomalies via reconstruction error |
| TranAD | Dual Reconstruction | More sensitive to subtle changes in data |
| Anomaly Transformer | Attention-based | Detects anomalies via temporal relationship discrepancies |

---

## 💻 Experiment Environment
All experiments were conducted using:

- **Platform**: Google Colab  
- **GPU**:
  - NVIDIA Tesla T4  
  - NVIDIA L4  
- **Framework**: PyTorch  

---

## 📊 Key Findings
- **Transformer Autoencoder**
  - Stable but less sensitive to subtle anomalies

- **TranAD**
  - High sensitivity but higher variance in anomaly scores

- **Anomaly Transformer**
  - Best overall performance:
    - Highest stability
    - Most consistent detection
    - Fastest inference time

---

## ⚠️ Important Notice

### 🔒 Dataset Availability
The dataset used in this research is **PRIVATE** and **cannot be shared** due to:
- Industrial data restrictions (oil & gas operational data)
- Confidentiality and usage limitations

---

### 🚫 Code Usage Restriction
All code in this repository:

- ❌ **Must NOT be used, copied, or modified without permission**
- ❌ Not allowed for commercial or academic use without approval
- ✔️ Provided for **reference and educational purposes only**

If you wish to use this code, please **contact the author for permission**.

---

## 👤 Author
**Steven Immanuel C Girsang**  
Bachelor of Data Science  
Telkom University  

---

## 📄 License
This project is **NOT open-source**.

All rights reserved.  
Please contact the author for usage permission.

---

## 📬 Contact
For inquiries, collaboration, or permission requests:

📧 stevenchristiano333@gmail.com