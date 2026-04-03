# Regression Analysis of COVID-19 Data 


## Description
Using concepts of **regression** and **regularization** to predict early Covid-19 cases. We shall use linear regression, polynomial regression and ridge regression to obtain a reasonably good estimate of the future cases. 

## Techniques Used

- **Machine Learning Modeling**: The abstraction of the Supervised Learning paradigm implemented. Collected data, in the form of a CSV, is loaded into the model. 
- **Data Visualization**: Representation of complex data into a simpler, visual format (such as graphs).   
- **Data Preprocessing**: Filtering and transforming raw data into a consistent, usable format.  
- **Performance Evaluation**: Appraisal of model through various metrics to evaluate the effectiveness and usefulness of the model. 

## Algorithms used 

#### Linear Regression  
- Supervised Learning algorithm 
-  Predicts continuous values by fitting a straight line that best represents the data 
#### Ridge Regression 
- Version of Linear Regression 
- Reduces overfitting by shrinking coefficients 
#### Polynomial Regression 
-  A variation of Linear Regression 
- The relationship between independent variable and dependent variable is non-linear

## Evaluation Metrics

### Mean Absolute Square 
Mean absolute square measures the average absolute difference between actual and predicted value. It treats all errors equally and provides result in the same unit. Gives a target variable. 

## Mean Squared Error 
Mean squared error calculates the average of squared differences between actual and predicted values. By squaring errors, it penalizes larger mistakes more strongly, making it sensitive to outliers.


## Use Cases 
*  **Prediction of new COVID cases**: The model is capable of predicting trends of mortailty and infection for COVID-19. 
* **National Health Evaluation**: Gives insights into the condition of the state's medical infrastructre. 
* **Template**: Acts as a primary template for medical forecasting, and a powerful tool for medical analytics.  

## Workflow 
1. **Data Loading and Preparation**
*  Load `covid_19_data.csv`
*  Format the data 
2. **Data Preprocessing and Visualization**
* Create a new dataframes as per requirement  
* Plot the data on a graph for interpretation
* Split the data for testing and training
3. **Model Training** 
* Using aforementioned forms of regression, fit the training data into each model
4. **Evaluation** 
* Calculate Mean Absolute Square for each model
* Compute Mean Squared Error for each model 
* Evaluate the performance for each model

## Project Components
| Component| Feature | Description| 
| ------------- | ------ | ------|
| Dataset  | `covid_19_data.csv` | Contains all data. Downloaded from Kaggle.com
| Environment| `Regression_Analysis_of_COVID19_Dataset_project.ipynb` | Jupyter Lab Notebook with workflow
| Documentation   | `Readme.md`| Overview of the project and additional information

## Libraries and Technologies Used
*  Python 3 (Programming Language) 
*  Jupyter Notebook (Environment) 
*  Pandas (Data Frames) 
*  Numpy (Data Preprocessing) 
*  Scipy (Scientific Calculations) 
*  Matplotlib (Data Visualization) 
*  Scikit-Learn (Data Preprocessing and ML model designing) 
