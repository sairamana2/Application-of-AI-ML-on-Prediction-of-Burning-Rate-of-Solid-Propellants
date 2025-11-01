# Application-of-AI-ML-on-Prediction-of-Burning-Rate-of-Solid-Propellants
Application of AI/ML on Prediction of Burning Rate of Solid Propellants

**1. Project Overview**

This project explores the use of machine learning (ML) models to predict the burning rate of solid propellants. The burning rate is a critical performance parameter in rocket motor design. By accurately modeling the complex, non-linear relationship between propellant composition and operational pressure, these ML models can serve as a rapid, cost-effective alternative to expensive and time-consuming experimental testing.

This repository includes:

A Python script (burn_rate_analysis.py) to load, process, and train 5 different ML models.

A comprehensive LaTeX report (aiml_burn_rate_report.tex) detailing the methodology and findings.

**2. Problem Statement**

The design of solid rocket motors depends on the accurate prediction of the propellant's burning rate. This rate is influenced by a large number of factors, including chemical ingredients, particle sizes, catalysts, and operating pressure. Traditional methods for determining this rate involve either simplified empirical laws (which are often inaccurate) or extensive experimental trials (which are costly and slow).

This project aims to build a robust predictive tool using a data-driven approach, leveraging machine learning to model these complex interactions and provide accurate burn rate predictions.

**3. The Dataset**

The study is based on a dataset compiled from open-literature sources, consisting of 148 valid propellant formulations. After cleaning and preprocessing, the dataset is structured as:

Input Features (X): 11 features representing the propellant's composition and operating conditions.

'NC+NG, %'

'Burning rate inhibitor, %'

'Catalyst, %'

'nAl, %'

'others, %'

'HMX, %'

'mAl, %'

'nDPN, %'

'Al'

'CL-20'

'nNi, %'

'Pressure, MPa' (This is the most critical feature)

Target Variable (y): The value to be predicted.

'Burning rate, mm/sec'

**4. Methodology**

A comparative analysis of five different machine learning regression models was performed.

**4.1. Models Evaluated**

Random Forest (RF): An ensemble of decision trees.

Artificial Neural Network (ANN): A multi-layer perceptron (MLP).

Support Vector Regression (SVR): A model that finds an optimal hyperplane to fit the data.

LightGBM (LGBM): A high-performance, gradient-boosting framework.

Gaussian Process Regression (GPR): A probabilistic model that provides predictions with confidence intervals.

**4.2. Workflow**

Data Preprocessing: The dataset is cleaned, and non-variant columns are dropped.

Train-Test Split: The data is split into an 80% training set (118 samples) and a 20% test set (30 samples).

Feature Scaling: All input features are standardized using StandardScaler to ensure all models are compared fairly.

Model Training: All 5 models are trained on the scaled training data.

Evaluation: Models are evaluated on the unseen test set using two key metrics:

R-squared (R²): The coefficient of determination. Closer to 1.0 is better.

Root Mean Squared Error (RMSE): The average error in the target unit (mm/sec). Lower is better.

**5. Results & Key Findings**

All models performed exceptionally well, demonstrating the high predictability of the dataset.

**5**.1. Model Performance Comparison****

Model

R-squared (R²)

RMSE (mm/sec)

LightGBM (LGBM)

0.9933

0.7495

Random Forest (RF)

0.9922

0.8174

Gaussian Process (GPR)

0.9912

0.8604

Support Vector (SVR)

0.9872

1.0361

Neural Network (NN)

0.9856

1.0967

The ensemble models (LGBM and RF) showed the strongest performance, with LightGBM achieving the highest accuracy.

**5.2. Key Finding: Feature Importance**

The Random Forest model was used to rank the importance of each input feature. The results were definitive:

Pressure, MPa was overwhelmingly the most important feature, accounting for 81.6% of the predictive power.

This finding empirically confirms the foundational principle of propellant combustion (Vieille's Law), where pressure is the primary driver of the burning rate.

**6. How to Run the Analysis**

**6.1. Requirements**

The Python script (burn_rate_analysis.py) requires the following libraries:

pandas

numpy

scikit-learn

lightgbm

matplotlib

**6.2. Installation**

You can install the necessary libraries using pip:

pip install pandas numpy scikit-learn lightgbm matplotlib


**6.3. Running the Script**

To run the complete analysis, simply execute the Python script:

python burn_rate_analysis.py


The script will:

Load and process the built-in dataset.

Train all 5 machine learning models.

Print the R² and RMSE scores for each model to the console.

Print the feature importance table.

Save a plot named model_comparison_plot_advanced.png to the directory, visually comparing the model performances.

**7. Project Report**

A detailed academic report, aiml_burn_rate_report.tex, is included. This LaTeX file contains the full write-up, including the introduction, literature survey, methodology, in-depth results, and conclusion.
