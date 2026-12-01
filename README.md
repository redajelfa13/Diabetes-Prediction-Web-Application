# Diabetes prediction

Web app that estimates diabetes risk from a few health indicators (age, BMI, HbA1c, blood glucose, hypertension, heart disease, smoking history). Random Forest trained on 300k records, FastAPI backend, React frontend.

## Model

The data is heavily imbalanced (about 3% diabetic), so accuracy alone says little.

| Metric (diabetic class, 60k test rows) | |
|---|---|
| Precision | 95.1% |
| Recall | 67.8% |
| Accuracy (overall) | 99.0% |

HbA1c and blood glucose are the strongest features.

The app also has a chart view of the dataset, user accounts (JWT) and a prediction history.

## Run

```bash
cd backend
pip install -r requirements.txt sqlalchemy pyjwt
uvicorn app.main:app --reload --port 8000
```

```bash
cd frontend
npm install && npm start
```

The model is trained from `data/diabetes.csv` on first start if `diabetes_model.pkl` is missing.

Student project, not a medical tool. Passwords are not hashed and the JWT secret is hard-coded.
