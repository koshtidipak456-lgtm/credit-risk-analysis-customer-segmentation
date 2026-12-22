# Credit Risk Analysis and Customer Segmentation Using Machine Learning

## Project Overview

This project demonstrates the application of Python and Machine Learning techniques to analyze customer application data, identify customer segments, visualize patterns, and predict annual income.

The practical uses the `application_record.csv` dataset and implements data preprocessing, exploratory data analysis, unsupervised learning, dimensionality reduction, and supervised regression.

**Important:** This notebook performs customer segmentation and annual income prediction. It does not directly predict loan default or credit risk because the dataset used here does not contain a credit-default outcome label.

## Objectives

- Perform data cleaning and preprocessing.
- Identify missing values and handle them appropriately.
- Explore customer demographics and income distribution.
- Segment applicants using K-Means Clustering.
- Visualize customer segments using PCA.
- Predict annual income using Linear Regression.
- Evaluate regression performance using standard metrics.

## Technologies and Libraries

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Algorithms

### 1. K-Means Clustering

An unsupervised machine learning algorithm used to divide applicants into different customer groups based on their demographic, financial, and other application characteristics.

The number of clusters is evaluated using the Silhouette Score.

### 2. Principal Component Analysis (PCA)

A dimensionality-reduction technique used to project the encoded customer data into two dimensions for visualizing customer clusters.

### 3. Linear Regression

A supervised machine learning algorithm used to predict annual income (`AMT_INCOME_TOTAL`) using available demographic and application-related features.

The model is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Project Workflow

1. Import Python libraries.
2. Upload and load the application dataset.
3. Explore the dataset and identify missing values.
4. Correct data types.
5. Handle missing values and engineer features.
6. Perform exploratory data visualization.
7. Prepare numerical and categorical features.
8. Apply K-Means clustering.
9. Analyze customer segments.
10. Visualize clusters using PCA.
11. Build a Linear Regression model.
12. Evaluate model performance.
13. Export processed data and customer segmentation results.

## Dataset

**Dataset file:** `application_record.csv`

The dataset contains customer application information, including:

- Customer ID
- Gender
- Car ownership
- Property ownership
- Income
- Education type
- Family status
- Housing type
- Age-related information
- Employment-related information
- Occupation

### Dataset Requirement

The original dataset is not included in this repository. Upload `application_record.csv` when running the notebook in Google Colab.

## How to Run the Project

1. Download or clone this repository.
2. Open the `.ipynb` file in Google Colab or Jupyter Notebook.
3. Upload the required `application_record.csv` dataset when prompted.
4. Execute the notebook cells sequentially.
5. Review the visualizations and model evaluation results.
6. Download the generated CSV output files.

## Generated Output Files

The notebook generates:

- `customer_segments_output.csv` – Customer records with assigned cluster labels.
- `customer_cluster_profile.csv` – Summary statistics for each customer segment.

## Key Learning Outcomes

- Practical understanding of data preprocessing.
- Application of unsupervised machine learning.
- Customer segmentation using K-Means.
- Visualization of high-dimensional data using PCA.
- Implementation of Linear Regression.
- Model evaluation using regression metrics.
- Understanding the difference between customer segmentation and actual credit-default prediction.

## Limitations

This practical does not establish whether a customer will repay or default on a loan. Actual credit-risk classification requires a suitable target variable, such as historical repayment or default status.

## Author

MBA – FinTech

## Disclaimer

This project is developed for educational and academic practical purposes. The model outputs should not be treated as actual financial or credit approval recommendations.
