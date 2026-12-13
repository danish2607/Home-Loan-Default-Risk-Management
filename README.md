# Home Loan Default – Risk Management

**Project ID:** PRCP-1006  
**Domain:** Banking  
**Project Type:** Classification
**Submitted BY:DANISH KHAN 
## Project Overview

This project focuses on analysing loan applicant information and historical financial records to identify factors associated with loan defaults.

The objective is to develop machine learning classification models that predict loan default risk and support informed credit-risk assessment.

## Datasets

The project uses seven datasets:

- Application Train
- Bureau
- Bureau Balance
- POS Cash Balance
- Credit Card Balance
- Previous Application
- Installments Payments

**Dataset Download:**  
https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1006-HomeLoanDef.zip

Download and extract the datasets into the `data` folder.

## Project Structure

```text
Home_Loan_Default-DM-Project/
├── data/
│   └── Seven CSV datasets
├── notebooks/
│   └── Home_Loan_Default.ipynb
├── README.md
└── requirements.txt
```

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data loading and exploration
2. Exploratory Data Analysis
3. Data cleaning and preprocessing
4. Feature engineering
5. Integration of historical financial datasets
6. Machine learning model development
7. Model evaluation and comparison
8. Feature importance analysis
9. Default risk segmentation
10. Conclusions and business recommendations

## Machine Learning Models

Three classification algorithms were developed:

- Logistic Regression
- Decision Tree
- Random Forest

Random Forest was selected as the final model based on its overall classification performance.

**Final Model Accuracy:** 78.82%  
**Final Model F1-Score:** 0.3014

## How to Run the Project

1. Clone or download this project.
2. Download and extract the datasets into the `data` folder.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook from the main project directory:

```bash
jupyter notebook
```

5. Open `notebooks/Home_Loan_Default.ipynb` and run all cells.

## Note

The datasets are not included in the repository due to their large size. Download them using the dataset link provided above.