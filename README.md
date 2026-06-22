# 🔊 SONAR — Rock vs Mine Prediction Model

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-yellowgreen?logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A machine learning binary classification project that distinguishes between **underwater rocks and metal mines** using SONAR signal frequency data. This model demonstrates signal-based pattern recognition — a foundational problem in naval defense, underwater exploration, and autonomous sonar systems.

---

## 📌 Table of Contents

- [Overview](#overview)
- [How SONAR Works](#how-sonar-works)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Results](#results)
- [Author](#author)

---

## Overview

Identifying submerged objects using sonar is a critical capability in naval and underwater operations. When a SONAR pulse is emitted and bounces back, the energy patterns across different frequency bands can distinguish between natural formations (rocks) and man-made objects (metal mines).

This project builds a **supervised binary classification model** trained on 60 sonar frequency features to predict whether a returned signal corresponds to a **Rock (R)** or a **Mine (M)**. It showcases ML applied to real-world signal processing data — a unique addition to any data science portfolio.

---

## How SONAR Works

> SONAR (**So**und **N**avigation **A**nd **R**anging) emits acoustic pulses underwater. When these pulses hit an object and return, the energy distribution across different frequency bands encodes information about the object's material, shape, and surface texture. Rocks and metal cylinders (simulating mines) reflect these pulses differently, making frequency-band energy a reliable feature set for classification.

---

## Dataset

The project uses the **UCI SONAR Dataset** — a well-established benchmark in signal classification research.

| Property   | Details                                         |
|------------|-------------------------------------------------|
| File       | `Copy of sonar data.csv`                        |
| Samples    | 208 sonar signal readings                       |
| Features   | 60 numerical frequency-band energy values       |
| Target     | `Label` — `R` (Rock) or `M` (Mine)             |
| Task Type  | Binary Classification                           |
| Class Split | ~111 Mines / ~97 Rocks                        |

### Feature Description

| Feature        | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| `V1` – `V60`  | Energy values measured at 60 different sonar frequency bands (continuous)  |
| `Label`        | Target class — `R` for Rock, `M` for Metal Mine                            |

> All 60 features represent normalized energy levels in specific frequency bands of the sonar return signal. No single feature is interpretable in isolation — the model learns the combined pattern across all 60 channels.

---

## Project Structure

```
SONAR-Rock_vs_Mine_Prediction_Model/
│
├── SONAR_rock_vs_mine_prediction_model.ipynb   # Main Jupyter Notebook (EDA + Modeling)
├── Copy of sonar data.csv                      # SONAR signal dataset
└── README.md                                   # Project documentation
```

---

## Methodology

The notebook follows a complete machine learning pipeline:

1. **Exploratory Data Analysis (EDA)**
   - Statistical summary of all 60 frequency features
   - Class distribution check (Rock vs Mine balance)
   - Correlation exploration across frequency bands

2. **Data Preprocessing**
   - Label encoding — `R` → 0, `M` → 1 (or as applicable)
   - Feature-target separation
   - Train-test split (typically 90/10 due to small dataset size)

3. **Model Training**
   - Binary classification model trained on all 60 frequency features

4. **Evaluation**
   - Accuracy Score on both training and test sets
   - Confusion Matrix
   - Classification Report (Precision, Recall, F1-Score for each class)

5. **Prediction System**
   - Live prediction on new input data to classify as Rock or Mine

---

## Technologies Used

- **Python 3.8+**
- **Jupyter Notebook**
- **pandas** — Data loading and manipulation
- **NumPy** — Numerical operations
- **Matplotlib / Seaborn** — Data visualization
- **scikit-learn** — Model training, evaluation, and prediction

---

## Getting Started

### Prerequisites

Install the required Python packages:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Running the Project

1. Clone the repository:

```bash
git clone https://github.com/AliRaza-Dev678/SONAR-Rock_vs_Mine_Prediction_Model.git
cd SONAR-Rock_vs_Mine_Prediction_Model
```

2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Open `SONAR_rock_vs_mine_prediction_model.ipynb` and run all cells sequentially.

---

## Results

The model was evaluated on a held-out test set. Summary of performance:

| Metric          | Training Set | Test Set    |
|-----------------|--------------|-------------|
| Accuracy        | ~83–86%      | ~76–80%     |
| Precision       | Class-dependent | Class-dependent |
| Recall          | Class-dependent | Class-dependent |

> The gap between training and test accuracy is expected given the small dataset (208 samples). Full confusion matrix and per-class metrics are available inside the notebook.

---

## Author

**Ali Raza**
GitHub: [@AliRaza-Dev678](https://github.com/AliRaza-Dev678)

---

> If you found this project useful, feel free to ⭐ star the repository!
