# Personalized Healthcare Recommendations: Blood Donation Drive 🩸


## 📌 Project Overview
This project applies Machine Learning and Data Analytics to a hematology/blood donation dataset. The primary objective is to predict the likelihood of a patient donating blood in the future and translate those predictive probabilities into **personalized, actionable outreach recommendations** for healthcare marketing teams.

By categorizing patients into "High Priority," "Warm Leads," and "Cold Leads," blood banks and healthcare organizations can optimize their marketing budgets and improve donor retention rates.

## 🛠️ Tools & Technologies
* **Environment:** Jupyter Notebook / VS Code
* **Language:** Python 3
* **Libraries:** * Data Manipulation: `pandas`, `numpy`
  * Visualization: `matplotlib`, `seaborn`
  * Machine Learning: `scikit-learn` (Logistic Regression, Random Forest, Gradient Boosting, SVM)

## 📊 Dataset & Feature Engineering
The model utilizes a blood donation dataset encompassing historical donation behavior. 
To improve model accuracy, we engineered several new behavioral features:

* **Recency:** Months since the last donation.
* **Frequency:** Total number of donations.
* **Time:** Total months since the first donation.
* **Tenure (Engineered):** Total months the donor has been active (Time - Recency).
* **Donation Velocity (Engineered):** How consistently the patient donates over their active tenure (Frequency / Time).
* *(Note: The 'Monetary' feature was removed during preprocessing to eliminate multicollinearity, as it was a direct scalar of Frequency).*

## ⚙️ Methodology
1. **Exploratory Data Analysis (EDA):** Visualizing target class imbalances, feature correlation, and behavioral distributions (e.g., Donation Velocity by Class).
2. **Data Preprocessing:** Utilizing stratified train-test splits to maintain class balance and standardizing features using `StandardScaler`.
3. **Model Training & Selection:** Evaluating multiple classifiers using the **ROC-AUC metric** (focusing on probability calibration rather than hard accuracy).
4. **Recommendation Engine:** Deploying the highest-performing model to assign customized marketing actions based on predictive thresholds.

## 🚀 The Recommendation Engine
The final output of the project is an automated recommendation system that prescribes outreach actions based on the predicted probability of donation (`P(Donation)`):

* **P(Donation) ≥ 0.70:** `High Priority` ➔ Send immediate SMS reminder.
* **0.35 ≤ P(Donation) < 0.70:** `Warm Lead` ➔ Add to monthly email drip campaign.
* **P(Donation) < 0.35:** `Cold Lead` ➔ Suppress to save marketing budget.

## 💻 Installation & Usage

1. Install required dependencies:

```bash
pip install pandas scikit-learn

2. Run the Project:
Ensure blood.csv is placed in the root directory.

3. Open the Python script or Jupyter Notebook.
Run the code to train the model and generate a sample recommendation for a new patient profile.