#  Anomaly Detection in Network Traffic

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![PyOD](https://img.shields.io/badge/PyOD-Anomaly%20Detection-purple?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat-square&logo=tensorflow)
![Dataset](https://img.shields.io/badge/Dataset-KDD%20Cup%201999-green?style=flat-square)
![Best Accuracy](https://img.shields.io/badge/Best%20Accuracy-96%25-brightgreen?style=flat-square)
![Best AUC](https://img.shields.io/badge/Best%20AUC-0.996-brightgreen?style=flat-square)

**A comparative study of 4 unsupervised anomaly detection algorithms — KNN, Isolation Forest,
AutoEncoder, and Variational AutoEncoder — applied to the KDD Cup 1999 network intrusion dataset.**

</div>

---

##  Overview

Network intrusions are often rare, making **supervised classification impractical** — most
attack types have very few labeled examples, and zero-day attacks are completely unknown at
training time.

This project applies **unsupervised anomaly detection** to identify malicious network traffic
without relying on labeled attack data. Four algorithms are systematically compared across
accuracy, recall, F1-score, and ROC-AUC to identify the most effective approach for
real-world cybersecurity applications.

> 💡 **Key Finding:** Deep learning approaches (AutoEncoder & VAE), when trained exclusively
> on normal traffic patterns, dramatically outperform classical methods — achieving 95–96%
> accuracy vs 66–80% for KNN and Isolation Forest — with VAE achieving the best overall
> performance (96% accuracy, F1: 0.98 macro, AUC: 0.990).

---

##  Results Summary

| Model | Accuracy | Anomaly Recall | Anomaly F1 | ROC-AUC | Notes |
|-------|----------|---------------|------------|---------|-------|
| KNN | 66% | 0.10 | 0.10 | 0.354 | Struggled to separate anomalies |
| Isolation Forest | 80% | 0.47 | 0.46 | — | Better, but limited anomaly recall |
| **AutoEncoder** | **95%** | **0.97** | **0.89** | **0.996** | Strong performance, high AUC |
| **VAE**  | **96%** | **0.97** | **0.90** | **0.990** | **Best overall — clear latent separation** |

**VAE** achieved the best classification results with 96% accuracy, Macro F1 of 0.94,
and t-SNE visualizations confirming strong latent space separation between normal and
anomalous traffic.

---

##  Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.8+ |
| Anomaly Detection | PyOD (KNN, Isolation Forest, AutoEncoder, VAE) |
| Deep Learning | TensorFlow, Keras |
| Dimensionality Reduction | PCA, t-SNE |
| Data Processing | NumPy, Pandas, Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Dataset | KDD Cup 1999 (Kaggle) |
| Environment | Jupyter Notebook / Kaggle Notebooks |

---

##  Dataset — KDD Cup 1999

| Property | Value |
|----------|-------|
| Total Records Available | 490,000 |
| Records Used | 110,000 (sampled without replacement) |
| Input Features | 42 |
| Categorical Features | protocol_type, service, flag |
| Target Label | Normal (0) / Anomaly (1) |
| Train / Test Split | 70% / 30% |
| Kaggle Link | [KDD Cup 1999 Dataset](https://www.kaggle.com/datasets/galaxyh/kdd-cup-1999-data) |

**Class Distribution:** Highly imbalanced — `normal.` and `neptune.` dominate, while
most attack types (satan, smurf, back, nmap, etc.) are severely underrepresented.

---

##  Project Pipeline

```
KDD Cup 1999 Dataset (490K records)
            ↓
    PHASE 1: DATA PREPROCESSING
    • Sample 110K records without replacement
    • Remove duplicate connection records
    • Verify: no missing values found
    • One-Hot Encoding: protocol_type, service, flag
    • Label Transformation: normal → 0, all attacks → 1 (binary)
    • Feature Scaling: MinMaxScaler → normalize all features to [0, 1]
            ↓
    PHASE 2: EXPLORATORY DATA ANALYSIS
    • Protocol distribution: ICMP & TCP dominate, UDP minimal
    • Service distribution: ecr_i dominant, private & http follow
    • Flag distribution: SF dominant, S0 & REJ follow
    • Class distribution: normal >> neptune >> all other attacks
    • Binary class plot: significant Normal vs Anomaly imbalance
            ↓
    PHASE 3: DIMENSIONALITY REDUCTION
    • PCA applied to reduce 42 features → compact representation
    • PCA-reduced features fed into KNN and AutoEncoder
    • t-SNE used for 2D visualization of model predictions
            ↓
    PHASE 4: MODEL TRAINING & EVALUATION
    ┌─────────────────────────────────────────────────────┐
    │  Model 1: KNN                                       │
    │  • n_neighbors=5, method='largest', random_state=42 │
    │  • contamination = actual anomaly rate (≤ 0.5)      │
    │  • Trained on PCA-reduced features                  │
    │  • Result: 66% accuracy, AUC = 0.354                │
    ├─────────────────────────────────────────────────────┤
    │  Model 2: Isolation Forest                          │
    │  • n_estimators=100, max_samples='auto'             │
    │  • contamination = actual anomaly rate (≤ 0.5)      │
    │  • random_state=42                                  │
    │  • Result: 80% accuracy, Anomaly F1 = 0.46          │
    ├─────────────────────────────────────────────────────┤
    │  Model 3: AutoEncoder (PyOD)                        │
    │  • Trained on NORMAL samples only (after PCA)       │
    │  • activation='relu', batch_norm=True               │
    │  • dropout_rate=0.05, epochs=100, batch_size=64     │
    │  • Threshold: 95th percentile reconstruction error  │
    │  • contamination: auto-calibrated (max 0.5)         │
    │  • Result: 95% accuracy, AUC = 0.996                │
    ├─────────────────────────────────────────────────────┤
    │  Model 4: Variational AutoEncoder (PyOD)            │
    │  • Trained on NORMAL samples only                   │
    │  • encoder: [input_dim, input_dim//2, input_dim//4] │
    │  • decoder: [input_dim//4, input_dim//2, input_dim] │
    │  • latent_dim=2, dropout_rate=0.1                   │
    │  • batch_norm=True, activation='relu'               │
    │  • beta=1.0, epoch_num=50, batch_size=64            │
    │  • Optimal threshold = 1.6569                       │
    │  • Result: 96% accuracy, AUC = 0.990    BEST        │
    └─────────────────────────────────────────────────────┘
            ↓
    PHASE 5: EVALUATION & VISUALIZATION
    • Confusion matrix per model (Seaborn heatmap)
    • Classification report: precision, recall, F1 per class
    • ROC curves with AUC scores — AutoEncoder vs VAE comparison
    • t-SNE 2D plots: true labels vs predicted labels per model
    • Model comparison table across all metrics
```

---

##  Per-Model Evaluation Details

### Model 1 — KNN
```
Accuracy: 66%     |  AUC: 0.354 (below random baseline)
Normal:   P=0.79, R=0.79, F1=0.79
Anomaly:  P=0.10, R=0.10, F1=0.10  ← struggled to detect attacks
Macro:    P=0.45, R=0.45, F1=0.45
```
> t-SNE showed noticeable overlap in predicted labels — KNN cannot
> effectively separate anomalies in high-dimensional network data.

---

### Model 2 — Isolation Forest
```
Accuracy: 80%
Normal:   P=0.88, R=0.87, F1=0.88
Anomaly:  P=0.46, R=0.47, F1=0.46  ← improved but limited recall
Macro:    P=0.67, R=0.67, F1=0.67
```
> t-SNE revealed clear clustering in true labels but overlap in
> Isolation Forest predictions, highlighting residual detection gaps.

---

### Model 3 — AutoEncoder 
```
Accuracy: 95%     |  AUC: 0.9960
Normal:   P=0.99, R=0.95, F1=0.97
Anomaly:  P=0.82, R=0.97, F1=0.89  ← high recall = few missed attacks
Macro:    P=0.91, R=0.96, F1=0.93
```
> Trained exclusively on normal traffic patterns.
> Anomalies flagged by high reconstruction error (95th percentile threshold).
> ROC curve shows near-perfect discrimination at low false positive rates.

---

### Model 4 — Variational AutoEncoder  BEST
```
Accuracy: 96%     |  AUC: 0.9901  |  Optimal threshold: 1.6569
Normal:   P=0.99, R=0.96, F1=0.98
Anomaly:  P=0.85, R=0.97, F1=0.90  ← strongest anomaly detection
Macro:    P=0.92, R=0.96, F1=0.94
```
> Probabilistic latent encoding (mean + variance) enables richer
> normal traffic representation. t-SNE showed strong, clean clustering
> of anomalies and normals — highest separation ability of all models.

---

##  Key Takeaways

**1. Deep Learning >> Classical Methods for Anomaly Detection**
AutoEncoder (95%) and VAE (96%) dramatically outperformed KNN (66%)
and Isolation Forest (80%), demonstrating that reconstruction-error-based
detection captures network traffic patterns far more effectively.

**2. Train on Normal Only = Effective Zero-Shot Attack Detection**
Both AutoEncoder and VAE were trained exclusively on normal traffic —
they never saw attack data — yet achieved 97% recall on anomalies.
This makes them highly viable for detecting zero-day attacks in production.

**3. VAE's Probabilistic Encoding Is The Key Differentiator**
VAE's latent space learns both mean and variance of normal data,
providing a richer and more robust representation than a standard
AutoEncoder — reflected in better t-SNE separation and slightly
higher overall accuracy.

**4. Threshold Selection Matters**
AutoEncoder used 95th percentile reconstruction error; VAE used
optimal threshold 1.6569 via ROC curve analysis. Careful threshold
tuning is critical — too low causes false positives, too high misses attacks.

**5. High Dimensionality Requires PCA**
The 42-feature KDD dataset with one-hot encoded categorical variables
created high-dimensional sparse inputs. PCA preprocessing was essential
for KNN and AutoEncoder to avoid the curse of dimensionality.

---

##  Repository Structure

```
anomaly-detection-network-traffic/
│
├──  anomaly_detection_autoencoders.ipynb
│   │
│   ├──  SETUP & DATA LOADING
│   │   ├── Load KDD Cup 1999 dataset (110K records sampled)
│   │   └── Library imports: PyOD, TensorFlow, Sklearn, Pandas, Matplotlib
│   │
│   ├──  PHASE 1 — DATA PREPROCESSING
│   │   ├── Duplicate removal — ensure unique connection records
│   │   ├── Missing value check — dataset confirmed complete
│   │   ├── One-Hot Encoding: protocol_type, service, flag
│   │   ├── Label binarization: normal → 0, attacks → 1
│   │   └── MinMaxScaler: normalize all numerical features to [0, 1]
│   │
│   ├──  PHASE 2 — EDA
│   │   ├── Protocol distribution (TCP, UDP, ICMP)
│   │   ├── Service distribution (ecr_i, private, http, ...)
│   │   ├── Flag distribution (SF, S0, REJ, ...)
│   │   ├── Class distribution: all attack types (imbalanced)
│   │   └── Binary class plot: Normal vs Anomaly
│   │
│   ├──  PHASE 3 — DIMENSIONALITY REDUCTION
│   │   ├── PCA: 42 features → compact representation
│   │   └── t-SNE: 2D visualization for model evaluation
│   │
│   ├──  PHASE 4A — KNN
│   │   ├── n_neighbors=5, method='largest', contamination=auto
│   │   ├── Trained on PCA-reduced features (normal + anomaly)
│   │   ├── Confusion matrix + classification report
│   │   ├── ROC curve: AUC = 0.354
│   │   └── Result: 66% accuracy — poor anomaly detection
│   │
│   ├──  PHASE 4B — ISOLATION FOREST
│   │   ├── n_estimators=100, max_samples='auto', random_state=42
│   │   ├── contamination = actual anomaly rate (clamped ≤ 0.5)
│   │   ├── Confusion matrix + classification report
│   │   ├── t-SNE: true vs predicted label visualization
│   │   └── Result: 80% accuracy — improved but limited
│   │
│   ├──  PHASE 4C — AUTOENCODER (PyOD)
│   │   ├── Trained on NORMAL samples only after PCA
│   │   ├── activation='relu', batch_norm=True, dropout=0.05
│   │   ├── epochs=100, batch_size=64, random_state=42
│   │   ├── Anomaly threshold: 95th percentile reconstruction error
│   │   ├── Confusion matrix + classification report
│   │   ├── ROC curve: AUC = 0.9960
│   │   └── Result: 95% accuracy, Anomaly Recall = 0.97
│   │
│   ├──  PHASE 4D — VARIATIONAL AUTOENCODER (PyOD)  BEST
│   │   ├── Trained on NORMAL samples only
│   │   ├── encoder: [input_dim, input_dim//2, input_dim//4]
│   │   ├── decoder: [input_dim//4, input_dim//2, input_dim]
│   │   ├── latent_dim=2, beta=1.0, dropout_rate=0.1
│   │   ├── batch_norm=True, epoch_num=50, batch_size=64
│   │   ├── Optimal threshold = 1.6569 (from ROC curve)
│   │   ├── Confusion matrix + classification report
│   │   ├── ROC curve: AUC = 0.9901
│   │   ├── t-SNE: strong anomaly/normal cluster separation
│   │   └── Result: 96% accuracy, F1 macro = 0.94 ← BEST
│   │
│   └──  PHASE 5 — MODEL COMPARISON
│       ├── Side-by-side ROC curves: AutoEncoder vs VAE
│       ├── t-SNE comparison: all 4 models
│       └── Final metric comparison table
│
└──  Anomaly_Detection_Presentation.pdf
    ├── Background & Problem Statement
    ├── Objective & Dataset Overview
    ├── Data Preprocessing & EDA
    ├── Model Configurations (KNN, IF, AE, VAE)
    ├── Evaluation Results per model
    ├── ROC Curve & t-SNE Comparisons
    ├── Challenges & Conclusion
    └── Key Findings
```

---

##  How To Run

### 1. Clone the Repository
```bash
git clone https://github.com/saiteja-pegallapati/anomaly-detection-network-traffic
cd anomaly-detection-network-traffic
```

### 2. Install Dependencies
```bash
pip install pyod tensorflow keras numpy pandas scikit-learn matplotlib seaborn jupyter
```

### 3. Download Dataset
Get the KDD Cup 1999 dataset from
[Kaggle](https://www.kaggle.com/datasets/galaxyh/kdd-cup-1999-data)
and place `kddcup.data_10_percent_corrected` in a `/data` folder.

### 4. Run the Notebook
```bash
jupyter notebook anomaly_detection_autoencoders.ipynb
```

>  No GPU required — all models run efficiently on CPU.
> Recommended: Google Colab or Kaggle Notebooks for easy setup.

---

##  Future Work

- Apply **LSTM AutoEncoder** for temporal sequence-aware anomaly detection
- Test on **CICIDS 2018** dataset for modern attack type coverage
- Deploy as a **real-time network monitoring API** using FastAPI + Docker
- Explore **semi-supervised approaches** using small amounts of labeled attack data
- Implement **online learning** to adapt thresholds to evolving traffic patterns

---

##  Authors

**Sai Teja Pegallapati**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/sai-teja-pegallapati)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat-square&logo=github)](https://github.com/saiteja-pegallapati)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/code/sivas1292/anomaly-detection-autoencoders)

---

<div align="center">

*University of Houston — MS Engineering Data Science*


</div>
