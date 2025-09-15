# predict-to-protect
Turning crash data into life-saving predictions for Chicago.

Chicago Traffic Crash Analysis

Predictive Modeling for Emergency Response Optimization

Overview

This project transforms Chicago traffic crash data into actionable insights for emergency responders, hospitals, insurers, and policymakers.
The goal is to predict injury severity from crash data so emergency services can prioritize resources, reduce fatalities, and save lives.

 Business Problem

Chicago records 2M+ crashes over multiple years.

Severe crashes cost the city $1B+ annually in healthcare and lost productivity.

Faster triage and smarter resource allocation can prevent deaths and reduce economic loss.

Stakeholders:

Emergency Medical Services (EMS): prioritize high-risk crashes for faster dispatch

Hospitals: forecast patient surges and optimize trauma staff scheduling

Insurers: improve risk assessment and claims processing

Policymakers: design safer roads, launch enforcement campaigns

 Data

Source: Chicago Data Portal

People dataset: 2,157,293 records

Vehicle dataset: 2,003,473 records

29–71 features per dataset

Key variables:

Demographics: age, sex, physical condition

Vehicle: type, make, year, safety equipment

Crash context: time, location, weather conditions

Challenges addressed:

Missing demographic values

Severe class imbalance (<1% fatal crashes)

High-cardinality variables (200+ vehicle makes)

Methodology

Data Preparation

Cleaned missing values

Addressed class imbalance (undersampling / class weights)

Engineered features (time, vehicle age, seatbelt use)

Modeling Approach

Baseline: Logistic Regression

Iterations: Random Forest, XGBoost

Hyperparameter tuning with GridSearchCV

Evaluation Metrics

Accuracy

F1-Weighted & F1-Macro (critical for imbalance)

ROC-AUC

 Results

Champion Model: XGBoost

Accuracy: 89%

F1-Weighted: 0.75

ROC-AUC: 0.87

Identified critical insights:

Seatbelt use reduces severe injury risk by 67%

Young (<25) and senior (>65) drivers most vulnerable

Older vehicles (10+ yrs) twice as likely to be in severe crashes

Peak crash times: 4–6 PM, 10 PM–2 AM, winter months

 Recommendations

EMS: integrate severity predictions into 911 dispatch for faster response

Hospitals: plan for seasonal surges with extra trauma staff

Insurers: update risk models & detect fraud with predictive features

Policymakers: enforce seatbelt use, target high-risk intersections, fund redesigns

 Repository Structure
├── data/              # (link or instructions to access raw data)
├── notebooks/         # Jupyter notebooks with data prep, EDA, and modeling
├── presentation/      # PDF presentation slides
├── README.md          # Project overview (this file)
└── requirements.txt   # Project dependencies

How to Run

Clone this repo

Install dependencies:

pip install -r requirements.txt


Open the notebook in notebooks/ and run step by step

 Next Steps

Deploy XGBoost model as an API for EMS integration

Build dashboards for hospitals & policymakers

Continuously retrain model with new crash data & IoT feeds

Author

Ann Mureithi – Data Science Student @ Moringa School
