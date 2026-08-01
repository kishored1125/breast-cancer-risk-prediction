# 🎀 Breast Cancer Survival Analysis & Risk Prediction

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2%2B-orange.svg)
![Lifelines](https://img.shields.io/badge/Lifelines-Survival%20Analysis-green.svg)
![Domain](https://img.shields.io/badge/Domain-Healthcare%20%26%20Oncology-brightgreen.svg)
![License](https://img.shields.io/badge/License-MIT-purple.svg)

An end-to-end Healthcare Data Science project integrating **Survival Analysis** (Kaplan-Meier Estimators & Cox Proportional Hazards) and **Supervised Machine Learning Classification** to predict long-term overall survival and assess breast cancer patient mortality risk profiles based on clinical, genomic, and demographic biomarkers.

---

## 📌 Project Highlights

- **Multivariate Survival Modeling**: Employs non-parametric Kaplan-Meier survival probability curves and multivariate **Cox Proportional Hazards (`lifelines`)** modeling with $L_2$ regularization (`penalizer=0.1`) to estimate hazard ratios across clinical biomarkers.
- **Biomarker Analysis**: Evaluates clinical parameters including Age at Diagnosis, Tumor Size, Mutation Count, Surgery Type, and Hormone Receptor Status (**ER, PR, HER2**).
- **Comparative Risk Classification**: Benchmarks multiple supervised learning algorithms (**Logistic Regression, Support Vector Machines, Decision Trees**) to classify patient survival status with full evaluation metrics (Accuracy, ROC-AUC, Confusion Matrices, and Classification Reports).

---

## 📂 Repository Structure

```text
breast-cancer-risk-prediction/
├── README.md                           # Comprehensive project documentation
├── requirements.txt                    # Python environment specifications
├── .gitignore                          # Excludes raw datasets, checkpoints, & OS caches
├── breast_cancer_risk_prediction.ipynb # Complete Jupyter Notebook (EDA, Survival, & ML)
└── docs/                               # Project presentation & capstone slides
    ├── Breast_Cancer_Capstone_Presentation.key
    └── Breast_Cancer_Capstone_TemplateBased.pptx
```

---

## 🔬 Pipeline & Methodology

1. **Data Cleaning & Imputation**:
   - Strips whitespace in feature headers and removes features with $>30\%$ missing values.
   - Applies median imputation for continuous numerical variables (`Age`, `Tumor Size`, `Mutation Count`) and mode imputation for categorical attributes (`ER/PR/HER2 Status`).
   - Corrects categorical spelling inconsistencies.
2. **Exploratory Data Analysis (EDA)**:
   - Visualizes feature distributions across patient demographics and tumor clinical stages.
3. **Survival Analysis (`lifelines`)**:
   - **Kaplan-Meier Curves**: Stratifies survival probability over time across surgical treatment options and biomarker profiles.
   - **Cox Proportional Hazards Model**: Quantifies relative hazard ratios associated with patient age, tumor diameter, and mutation density.
4. **Supervised Risk Classification**:
   - Encodes categorical biomarkers via `LabelEncoder` and normalizes continuous attributes via `StandardScaler`.
   - Trains baseline classifiers (**Logistic Regression**, **SVM**, **Decision Tree**) to predict overall patient mortality status.
   - Evaluates performance using **ROC-AUC curves**, Confusion Matrices, and Precision-Recall metrics.

---

## ⚡ Installation & Execution

### Prerequisites
- Python 3.9+
- Jupyter Notebook / Google Colab

### 1. Clone the Repository
```bash
git clone https://github.com/kishored1125/breast-cancer-risk-prediction.git
cd breast-cancer-risk-prediction
```

### 2. Create Virtual Environment & Install Dependencies
```bash
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Launch Notebook
```bash
jupyter notebook breast_cancer_risk_prediction.ipynb
```

---

## 📁 Dataset Acquisition Note

> [!NOTE]
> Raw clinical dataset CSVs are excluded via `.gitignore` to conform to GitHub repository size guidelines and patient privacy conventions.
> 
> To run the pipeline locally:
> 1. Download clinical breast cancer datasets (e.g., METABRIC or Wisconsin Diagnostic Breast Cancer WDBC dataset from [Kaggle](https://www.kaggle.com/) or [cBioPortal](https://www.cbioportal.org/)).
> 2. Place the CSV file into the working root directory.

---

## 🎓 Academic Context

Developed as part of the **MSc Artificial Intelligence** capstone coursework at the **University of Surrey**.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for details.
