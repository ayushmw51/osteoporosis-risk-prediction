# 🦴 Predicting Osteoporosis Risk Using Machine Learning

A supervised machine learning project that predicts whether a patient is at risk of **osteoporosis** based on demographic, medical, and lifestyle features. The project covers the complete data science workflow — data cleaning, exploratory data analysis (EDA), feature encoding, model training, hyperparameter tuning, and evaluation — and includes a Power BI dashboard for visual reporting.

## 📌 Project Overview

Osteoporosis is a bone disease that increases fracture risk, and early identification of high-risk patients can support timely medical intervention. This project builds and compares four classification models — Logistic Regression, Decision Tree, Random Forest, and Support Vector Machine (SVM) — to predict osteoporosis risk, then tunes the best-performing model using `GridSearchCV`.

**Project Objective:** Build a machine learning classification model that predicts whether a patient is at risk of osteoporosis based on medical, demographic, and lifestyle features.

## 🗂️ Repository Structure

```
.
├── Osteoporosis.ipynb                                  # Main Jupyter notebook (EDA, preprocessing, modeling, evaluation)
├── Osteoporosis_Steps.docx                              # Step-by-step written documentation of the workflow
├── Predicting_Osteoporosis_Risk_Using_Machine_Learning.pptx   # Project presentation slides
├── osteoporosis.pbix                                    # Power BI dashboard for data visualization
├── model.pkl                                            # Final trained model (serialized with pickle)
├── requirements.txt                                     # Python dependencies
└── README.md                                            # Project documentation
```

## 📊 Dataset

The dataset used is the **Osteoporosis Risk Prediction** dataset (1,958 records, 16 columns), which is commonly available on Kaggle. It includes the following features:

| Category | Features |
|---|---|
| Demographic | Age, Gender, Race/Ethnicity |
| Medical | Hormonal Changes, Family History, Medical Conditions, Medications, Prior Fractures |
| Lifestyle | Body Weight, Calcium Intake, Vitamin D Intake, Physical Activity, Smoking, Alcohol Consumption |
| Target | Osteoporosis (0 = No, 1 = Yes) |

> ⚠️ **Note:** The raw dataset CSV (`osteoporosis.csv`) is **not included** in this repository. Download it from Kaggle (search "Osteoporosis Risk Prediction") and place it in the project root before running the notebook, or update the file path in the first few cells of `Osteoporosis.ipynb`.

## 🔄 Project Workflow

1. **Import Libraries** — pandas, numpy for data handling
2. **Load Dataset** — read the patient dataset
3. **Exploratory Data Analysis (EDA)** — shape, dtypes, missing values, distributions
4. **Handle Missing Values** — numerical → mean, categorical → mode
5. **Remove Duplicates** — improve data quality
6. **Visual EDA** — age distribution, class balance, smoking/alcohol vs. osteoporosis, correlation heatmap
7. **Encode Categorical Variables** — `LabelEncoder`
8. **Feature/Target Split** — define `X` and `y`
9. **Train/Test Split** — 80% train, 20% test
10. **Feature Scaling** — `StandardScaler` for Logistic Regression and SVM
11. **Model Training** — Logistic Regression, Decision Tree, Random Forest, SVM
12. **Hyperparameter Tuning** — `GridSearchCV` on Random Forest
13. **Model Evaluation** — accuracy, precision, recall, F1-score, confusion matrix
14. **Feature Importance Analysis** — identify top osteoporosis risk factors
15. **Model Comparison & Conclusion**

## 📈 Model Performance

| Model | Accuracy |
|---|---|
| Logistic Regression | 80.9% |
| Decision Tree | 82.7% |
| SVM | 82.1% |
| **Random Forest** | **84.4%** |
| Random Forest (tuned, `GridSearchCV`) | 83.7% |

**Random Forest** was selected as the best-performing model. Age, smoking, and calcium intake emerged as the most important predictors of osteoporosis risk.

## 📊 Power BI Dashboard

`osteoporosis.pbix` contains an interactive Power BI dashboard that visualizes risk factor trends and dataset insights. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows only).

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn
- **Tools:** Jupyter Notebook, Power BI, Microsoft PowerPoint, Microsoft Word
- **ML Models:** Logistic Regression, Decision Tree, Random Forest, SVM
- **Model Tuning:** GridSearchCV

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Usage

```bash
# Launch Jupyter Notebook
jupyter notebook Osteoporosis.ipynb
```

To use the pre-trained model directly:

```python
import pickle

with open("model.pkl", "rb") as f:
    model = pickle.load(f)

prediction = model.predict(your_input_data)
```

## 🔑 Key Findings

- **Age** is one of the strongest predictors of osteoporosis risk.
- **Smoking** and **lower calcium intake** are associated with higher osteoporosis risk.
- The dataset is reasonably balanced between the two outcome classes, which supports reliable model training.
- **Random Forest** outperformed Logistic Regression, Decision Tree, and SVM on this dataset.

## 🔮 Future Scope

- Deploy the model as a web application (e.g., Flask/Streamlit) for real-time risk prediction.
- Test additional algorithms such as XGBoost or Gradient Boosting.
- Incorporate larger and more diverse clinical datasets to improve generalizability.
- Add SHAP/LIME-based explainability for clinical interpretability.

## 👤 Author

**Ayush Kumar**
Research Project — First Quadrant Labs

## 📄 License

This project is licensed under the MIT License — feel free to use, modify, and distribute with attribution. See the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This project is for educational and research purposes only. It is **not** intended for clinical or diagnostic use. Always consult a qualified healthcare professional for medical advice.
