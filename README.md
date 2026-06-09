# Titanic Survival Rate Prediction
A machine learning classification project that predicts the survival likelihood of passengers aboard the RMS Titanic, based on demographic and ticket information.

## Project Overview
The sinking of the Titanic in 1912 is one of the most well-documented maritime disasters in history. This project uses the Titanic passenger dataset to explore a central question:

What kinds of people were more likely to survive — and why?

Using Python and a supervised machine learning pipeline, this project moves from raw data through cleaning, exploration, feature engineering, and model training to produce a classification model capable of predicting passenger survival.


## Data Cleaning & Preprocessing
The raw dataset contained several quality issues that were addressed before modelling:

* Missing values in Age: filled using median age values grouped by passenger class and gender
* Missing values in Embarked: filled with the most frequent embarkation port
* Cabin column: dropped due to a high proportion of missing values (~77%)
* Irrelevant columns: Name, Ticket, and PassengerId were dropped as they carry no predictive value
* Encoding: categorical variables (Sex, Embarked) were converted to numeric format using label encoding


## Exploratory Data Analysis (EDA)
Key patterns uncovered during the exploration phase:

* Overall survival rate: approximately 38% of passengers survived
* Gender: female passengers had a significantly higher survival rate (~74%) compared to male passengers (~19%), reflecting the "women and children first" evacuation protocol
* Passenger class: 1st class passengers survived at a much higher rate (~63%) than 2nd (~47%) or 3rd class (~24%) passengers, highlighting the role of socioeconomic status
* Age: children (under 10) had above-average survival rates; elderly passengers fared worse
* Fare: passengers who paid higher fares are typically in 1st class and had better survival outcomes
* Embarkation port: passengers who boarded at Cherbourg showed the highest survival rate, partly due to the higher proportion of 1st class passengers at that port


## Feature Engineering
To improve model performance, the following features were engineered:

* FamilySize: combined SibSp and Parch into a single family size feature
* IsAlone: binary flag indicating whether a passenger was travelling alone
* Age and fare binning: continuous values were grouped into categorical bins to reduce noise


## Model Training & Evaluation
A classification model was trained on the processed dataset to predict survival outcomes. The model was evaluated using standard classification metrics:
* MetricScoreAccuracy~82%
* Precision~80%
* Recall~76%
* F1 Score~78%

Note: Update these values with your actual model output results.


## Key Findings & Conclusions
The analysis confirmed that survival on the Titanic was far from random. Several factors were strongly predictive:

Sex was the strongest predictor: being female dramatically increased survival probability
Passenger class acted as a proxy for privilege: access to lifeboats was not equal across classes
Travelling alone reduced survival odds: passengers with family on board had slightly better outcomes
Age mattered at the extremes: very young children were prioritised; older passengers had lower survival rates
Higher fare correlated with survival: not purely because of wealth, but because higher-fare passengers were typically in better-positioned cabins closer to the deck

These findings tell a human story: survival was shaped as much by social structure and inequality as by circumstance.

## Tools & Technologies

* `Python`
* `Jupyter Notebook`
* `Pandas`: data manipulation and cleaning
* `NumPy` numerical operations
* `Matplotlib / Seaborn` for data visualisation
* `Scikit-learn` model training, preprocessing, and evaluation


## Project Structure
Titanic-Survival-Rate-Prediction/
│
└── titanic_survival_classification-checkpoint.ipynb   # Main analysis notebook

## How to Run

Clone the repository:

`bash`   git clone `https://github.com/Ballistic-02/Titanic-Survival-Rate-Prediction.git`

Open the notebook:

`bash`   `jupyter notebook titanic_survival_classification-checkpoint.ipynb`

Run all cells in order from top to bottom.


# Author
Adeoye Boluwatife Emmanuel
Data Analytics Professional

📧 boluwatifeadeoye02@gmail.com
💼 linkedin.com/in/bea2002
🌐 ballistic-02.github.io


This project was completed as part of a data analytics training program.
