========================================================
        SALES FORECASTING CAPSTONE PROJECT
========================================================

Project Title:
Sales Forecasting Using Machine Learning Techniques

--------------------------------------------------------
PROJECT OVERVIEW
--------------------------------------------------------

This project focuses on analyzing restaurant sales data
and building machine learning models to forecast future
sales accurately.

The project includes:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Model Building
- Model Evaluation
- Future Sales Forecasting

Three machine learning models were implemented:
1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor

Among all models, XGBoost achieved the best forecasting
performance with the lowest RMSE and highest R² Score.

--------------------------------------------------------
BUSINESS OBJECTIVE
--------------------------------------------------------

The main objective of this project is to help businesses:
- Predict future sales trends
- Improve inventory management
- Optimize staffing decisions
- Reduce wastage
- Improve revenue planning

--------------------------------------------------------
DATASETS USED
--------------------------------------------------------

1. restaurants.csv
   Contains restaurant/store information

2. items.csv
   Contains item details such as:
   - Item name
   - Calories
   - Cost
   - Store ID

3. sales.csv
   Contains historical sales records including:
   - Date
   - Item sold
   - Price
   - Item count

--------------------------------------------------------
TECHNOLOGIES USED
--------------------------------------------------------

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

--------------------------------------------------------
MACHINE LEARNING WORKFLOW
--------------------------------------------------------

1. Data Collection
2. Data Cleaning
3. Dataset Merging
4. Exploratory Data Analysis
5. Feature Engineering
6. Model Training
7. Model Evaluation
8. Sales Forecasting

--------------------------------------------------------
MODEL PERFORMANCE
--------------------------------------------------------

Linear Regression
- RMSE : 244.21
- MAE  : 196.04
- R² Score : 7.65%

Random Forest Regressor
- RMSE : 60.13
- MAE  : 47.67
- R² Score : 94.40%

XGBoost Regressor
- RMSE : 58.12
- MAE  : 46.89
- R² Score : 94.77%

Best Performing Model:
XGBoost Regressor

--------------------------------------------------------
HOW TO RUN THE PROJECT
--------------------------------------------------------

1. Install required libraries:

   pip install -r requirement.txt

2. Open the Jupyter Notebook:

   main.ipynb

3. Run all cells sequentially.

--------------------------------------------------------
PROJECT STRUCTURE
--------------------------------------------------------

CAPSTONE PROJECT/
│
├── Datasets/
│   ├── restaurants.csv
│   ├── items.csv
│   └── sales.csv
│
├── main.ipynb
├── requirement.txt
├── README.txt
└── capstone3problemstatement.pdf

--------------------------------------------------------
FUTURE IMPROVEMENTS
--------------------------------------------------------

- LSTM-based forecasting
- Real-time forecasting dashboard
- Hyperparameter tuning
- Deployment using Flask/Django
- Integration with Power BI or Streamlit

--------------------------------------------------------
AUTHOR
--------------------------------------------------------

Soham Kandalkar

--------------------------------------------------------
THANK YOU
--------------------------------------------------------