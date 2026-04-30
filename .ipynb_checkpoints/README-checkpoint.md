# California Housing Price Prediction 🏡📈

This project focuses on predicting housing prices in California using machine learning techniques. We perform a comprehensive end-to-end data science workflow—from exploratory data analysis (EDA) and data preprocessing to model building and evaluation.

The dataset used for this project is the **California Housing Data**, which can be found on Kaggle: [California Housing Data](https://www.kaggle.com/datasets/dhirajnirne/california-housing-data).

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Dataset Description](#dataset-description)
3. [Technologies Used](#technologies-used)
4. [Project Workflow](#project-workflow)
5. [Models Implemented](#models-implemented)
6. [Repository Structure](#repository-structure)
7. [How to Run](#how-to-run)

---

## 📖 Project Overview

The main objective of this project is to build machine learning regression models capable of predicting the median house value for Californian districts based on various census data features (like population, median income, housing median age, etc.). 

By exploring the correlations between these features and handling multicollinearity using Variance Inflation Factor (VIF), we aim to create robust and accurate predictive models.

## 📊 Dataset Description

The dataset consists of **20,640 records** and **10 features**:
* **longitude & latitude**: Geographical coordinates of the district.
* **housing_median_age**: Median age of a house within a block.
* **total_rooms**: Total number of rooms within a block.
* **total_bedrooms**: Total number of bedrooms within a block.
* **population**: Total number of people residing within a block.
* **households**: Total number of households, a group of people residing within a home unit.
* **median_income**: Median income for households within a block of houses (measured in tens of thousands of US Dollars).
* **median_house_value** *(Target)*: Median house value for households within a block (measured in US Dollars).
* **ocean_proximity**: Location of the house with respect to the ocean/sea.

## 🛠️ Technologies Used

* **Language**: Python 3.x
* **Data Manipulation**: Pandas, NumPy
* **Data Visualization**: Matplotlib, Seaborn
* **Machine Learning**: Scikit-Learn
* **Statistical Analysis**: Statsmodels (VIF)

## 🔄 Project Workflow

The Jupyter Notebook follows a structured 8-step approach:
1. **Data Set Description**: Loading the dataset and understanding the shape, columns, and data types.
2. **Data Preparation**: Checking for missing values, duplicates, and cleaning the data.
3. **Exploratory Data Analysis (EDA)**: Visualizing the distribution of numerical features and categorical data (e.g., `ocean_proximity`).
4. **Correlation Analysis**: Analyzing relationships between features using heatmaps to identify strong predictors and redundant variables.
5. **Preprocessing**: Removing outliers, handling multicollinearity using Variance Inflation Factor (VIF), and encoding categorical variables.
6. **Dataset Preparing**: Splitting the data into training and testing sets, and scaling features using StandardScaler/RobustScaler.
7. **Modelling**: Training multiple regression models.
8. **Evaluation**: Assessing model performance using metrics like R² Score, Mean Absolute Error (MAE), Mean Squared Error (MSE), and Mean Absolute Percentage Error (MAPE).

## 🤖 Models Implemented

Three different linear models were developed to predict housing prices:
* **Linear Regression**: A standard multiple linear regression model.
* **Lasso Regression (L1 Regularization)**: Used to prevent overfitting and perform feature selection by shrinking less important feature coefficients to zero.
* **Ridge Regression (L2 Regularization)**: Used to handle multicollinearity and prevent overfitting by penalizing large coefficients.

## 📁 Repository Structure

```text
├── housing.csv                                  # The California Housing dataset
├── california-housing-prices-prediction.ipynb   # Main Jupyter Notebook with code and analysis
└── README.md                                    # Project documentation
```

## 🚀 How to Run

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/Ritwiksahoo0204/House-Pricing-Prediction.git
   ```
2. Navigate to the project directory:
   ```bash
   cd California_Houses_Price_Prediction
   ```
3. Install the required Python libraries (if not already installed):
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
   ```
4. Open the Jupyter Notebook to view and run the code:
   ```bash
   jupyter notebook california-housing-prices-prediction.ipynb
   ```
