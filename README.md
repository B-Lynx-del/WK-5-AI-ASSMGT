🔍 AI Development Workflow Assignment
Predicting Patient Readmission & Student Dropout Risk

Welcome to a hands-on AI project that tackles two real-world challenges using ethical, interpretable, and production-ready machine learning:

🏥 Hospital Readmission Prediction: Flag patients at risk of being readmitted within 30 days

🎓 Student Dropout Prediction: Identify students likely to drop out early for timely support

Built with fairness, transparency, and impact in mind.

📦 What’s Inside
End-to-end ML pipelines for healthcare and education

SHAP-based model explanations

Bias detection and fairness audits

HIPAA & FERPA compliance strategies

Modular Python code, Jupyter notebooks, and full documentation

🛠️ Quick Setup
Requirements
Python 3.8+

pip

Virtual environment (recommended)

Install in 3 Steps
bash
# 1. Clone the repo
git clone https://github.com/yourusername/ai-workflow-assignment.git
cd ai-workflow-assignment

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows

# 3. Install dependencies
pip install -r requirements.txt
🚦 How to Use
Run Predictions
bash
cd src
python student_dropout_prediction.py
python hospital_readmission_prediction.py
Try It on New Data
python
# Load model and predict dropout risk
with open('../models/student_dropout_model.pkl', 'rb') as f:
    model = pickle.load(f)

risk_score = model.predict_proba([new_student])[0][1]
print(f"Dropout Risk: {risk_score:.2%}")
Explore with Jupyter
bash
jupyter notebook
Open:

01_student_dropout_eda.ipynb

02_hospital_readmission_eda.ipynb

🤖 Model Highlights
Model	Accuracy	Recall	AUC-ROC	Key Algorithm
Student Dropout	90%	80%	0.88	Random Forest
Hospital Readmission	90%	80%	0.90	XGBoost
✅ Fairness metrics balanced across race ✅ SHAP explanations for every prediction ✅ Real-world deployment ready

📊 Datasets
Student Dataset: 10,000 records, 12 features, 15% dropout rate

Hospital Dataset: 10,000 records, 15 features, 18% readmission rate

Synthetic data used for privacy compliance

✨ Features You’ll Love
🔍 Bias detection & fairness constraints

📈 SHAP-based interpretability

🧼 Clean preprocessing pipeline

🧪 Unit-tested modules

🔐 Privacy-first design (HIPAA & FERPA)

📈 Results Snapshot
Student Model Confusion Matrix

Code
Actual: Retained → 1,210 predicted retained, 65 predicted dropout  
Actual: Dropout  → 45 predicted retained, 180 predicted dropout
Hospital Model Confusion Matrix

Code
Actual: No Readmit → 1,140 predicted no, 90 predicted yes  
Actual: Readmit    → 55 predicted no, 215 predicted yes
⚖️ Ethics First
🔐 Data privacy: AES-256 encryption, role-based access, Safe Harbor de-ID

⚖️ Bias mitigation: Equalized odds, adversarial debiasing, fairness dashboards

📢 Transparency: SHAP values, model cards, user explanations

🧠 Human-in-the-loop: Models support—not replace—clinicians and advisors

🧪 Run Tests
bash
pytest tests/
pytest tests/test_preprocessing.py -v
pytest --cov=src tests/
📚 Docs & Slides
