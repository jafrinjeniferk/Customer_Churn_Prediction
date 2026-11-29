# Customer Churn Prediction

## About the Project
Customer Churn Prediction is a Python-based Machine Learning project that predicts whether a customer is likely to leave or continue using a service. The system analyzes customer information such as age, gender, tenure, monthly charges, contract type, and satisfaction score to identify potential churn.

## Features
- Customer data analysis using Pandas.
- Data preprocessing and categorical encoding.
- Random Forest Classification model.
- Training and testing data splitting.
- Model accuracy evaluation.
- Interactive customer input and churn prediction.
- Predicts whether a customer is likely to churn or stay.

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Machine Learning
- Random Forest Classifier

## Dataset
The dataset contains customer details including:

- CustomerID
- Gender
- Age
- Tenure
- MonthlyCharges
- Contract
- SatisfactionScore
- Churn

**Churn Labels:**
- 0 – Customer is likely to stay.
- 1 – Customer is likely to churn.

## How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/jafrinjeniferk/Customer_Churn_Prediction.git
```

### 2. Navigate to the Project Folder
```bash
cd Customer_Churn_Prediction
```

### 3. Install Dependencies
```bash
pip install -r reqirements.txt
```

### 4. Run the Python Program
```bash
python churn_prediction.py
```

### 5. Enter Customer Details
Provide the requested customer information in the terminal to receive a churn prediction.

## Sample Output

```text
Dataset Loaded Successfully!

Accuracy: XX.XX %

Enter Customer Details

Gender (Male/Female): Female
Age: 24
Tenure (months): 1
Monthly Charges: 1900
Contract (Monthly/Yearly): Monthly
Satisfaction Score (1-10): 1

Prediction: Customer Likely To Churn

Check another customer? (yes/no): yes

Enter Customer Details

Gender (Male/Female): Male
Age: 50
Tenure (months): 36
Monthly Charges: 600
Contract (Monthly/Yearly): Yearly
Satisfaction Score (1-10): 8

Prediction: Customer Likely To Stay

Check another customer? (yes/no): no
```

## Machine Learning Algorithm
**Random Forest Classifier** is used to train the model based on customer features. It combines multiple decision trees to make classification predictions.

## Project Goal
To identify customers who are likely to discontinue a service and support businesses in improving customer retention strategies.

## Author
Jafrin Jenifer K
