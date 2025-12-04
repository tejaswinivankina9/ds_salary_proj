# Data Science Salary Estimator: Project Overview

* Developed a tool that estimates data science salaries (MAE ~ $ 11K) to help data scientists negotiate their income during the hiring process.
* Scraped over 1000 job descriptions from Glassdoor using Python and Selenium.
* Engineered features from the text of each job description to quantify the value companies put on Python, Excel, AWS, and Spark.
* Optimized Linear, Lasso, and Random Forest Regressors using GridSearchCV to reach the best model.
* Built a client-facing API using Flask.

## Code and Resources Used

**Python Version:** 3.7
**Packages:** pandas, numpy, sklearn, matplotlib, seaborn, selenium, flask, json, pickle
**For Web Framework Requirements:** ```pip install -r requirements.txt```
**Scraper Reference:** https://github.com/arapfaik/scraping-glassdoor-selenium
**Scraper Article:** https://towardsdatascience.com/selenium-tutorial-scraping-glassdoor-com-in-10-minutes-3d0915c6d905
**Flask Productionization:** https://towardsdatascience.com/productionize-a-machine-learning-model-with-flask-and-heroku-8201260503d2

## YouTube Project Walk-Through
https://www.youtube.com/playlist?list=PL2zq7klxX5ASFejJj80ob9ZAnBHdz5O1t

## Web Scraping
The web scraper was configured to extract 1000 job postings from glassdoor.com. For each job, the following information was collected:
* Job title
* Salary Estimate
* Job Description
* Rating
* Company
* Location
* Company Headquarters
* Company Size
* Company Founded Date
* Type of Ownership
* Industry
* Sector
* Revenue
* Competitors

## Data Cleaning
After scraping the data, it was cleaned to ensure usability for the model. The following changes and variables were implemented:

* Parsed numeric data out of salary
* Created columns for employer provided salary and hourly wages
* Removed rows without salary data
* Parsed rating out of company text
* Created a new column for company state
* Added a column indicating if the job was at the company's headquarters
* Transformed founded date into age of company
* Created columns for specific skills listed in the job description:
    * Python
    * R
    * Excel
    * AWS
    * Spark
* Created columns for simplified job title and Seniority
* Created a column for description length

## EDA
Distributions of the data and value counts for various categorical variables were analyzed. Below are highlights from the pivot tables:

![alt text](https://github.com/PlayingNumbers/ds_salary_proj/blob/master/salary_by_job_title.PNG "Salary by Position")
![alt text](https://github.com/PlayingNumbers/ds_salary_proj/blob/master/positions_by_state.png "Job Opportunities by State")
![alt text](https://github.com/PlayingNumbers/ds_salary_proj/blob/master/correlation_visual.png "Correlations")

## Model Building

First, categorical variables were transformed into dummy variables. The data was then split into training and tests sets with a test size of 20%.

Three different models were evaluated using Mean Absolute Error (MAE). MAE was chosen for its interpretability and because outliers are not particularly detrimental for this specific application.

The models tested were:
* Multiple Linear Regression - Baseline for the model
* Lasso Regression - Chosen because the sparse data from many categorical variables often benefits from normalized regression.
* Random Forest - Selected for its ability to handle sparsity and non-linear relationships.

## Model Performance
The Random Forest model outperformed the other approaches on the test and validation sets.
* Random Forest: MAE = 11.22
* Linear Regression: MAE = 18.86
* Ridge Regression: MAE = 19.67

## Productionization
A Flask API endpoint was built and hosted on a local webserver. The API endpoint takes in a request with a list of values from a job listing and returns an estimated salary.

---

## About the Developer
Tejaswini Vankina is an SAP Functional Analyst with experience in SAP S/4HANA implementations across Finance, Procurement, and Supply Chain operations. With a strong background in data migration, business process analysis, and Power BI reporting, she maintains this project to demonstrate the application of machine learning in optimizing business and financial decision-making.

**Contact Information:**
* Email: tejaswinivankina9@gmail.com
* LinkedIn: https://www.linkedin.com/in/tvankina
* GitHub: https://github.com/tvankina