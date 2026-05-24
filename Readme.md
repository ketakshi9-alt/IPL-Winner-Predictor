# IPL Winner Predictor

A Machine Learning based IPL Cricket Winner Predictor built using Python, Scikit-Learn, Pandas, and Streamlit.  
This project predicts the winning probability of a team during the second innings of an IPL match.

---

# Features

- Predicts match winning probability in real-time
- Uses Logistic Regression Machine Learning model
- Interactive Streamlit web application
- IPL historical data analysis
- Calculates:
  - Current Run Rate (CRR)
  - Required Run Rate (RRR)
  - Runs Left
  - Balls Left
  - Wickets Remaining

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Streamlit
- Matplotlib
- Seaborn
- Pickle

---

# Project Structure

```bash
Cricket Winner Predictor/
│
├── app.py                 # Streamlit Web App
├── ipl.py                 # Model Training Script
├── pipe.pkl               # Trained ML Model
├── final_df               # Processed Dataset
├── requirements.txt       # Required Libraries
├── readme.md              # Project Documentation
│
├── Dataset/
│   ├── deliveries.csv     # Ball-by-ball IPL dataset
│   └── matches.csv        # Match dataset

Installation

1️ Clone the Repository

* git clone https://github.com/ketakshi9-alt/IPL-Winner-Predictor.git
* cd IPL-Winner-Predictor

2️ Install Required Libraries

* pip install -r requirements.txt

If pip does not work:

* python -m pip install -r requirements.txt

▶ Run the Project

* streamlit run app.py

* If Streamlit command is not recognized:

python -m streamlit run app.py

-- Dataset Used

This project uses IPL historical datasets:
* deliveries.csv
* matches.csv

Datasets contain:
* Ball-by-ball match data
* Team details
* Match results
* Venues
* Player dismissals
* Runs scored

-- Machine Learning Model

Algorithm Used:
* Logistic Regression

Pipeline Includes:
* OneHotEncoder
* ColumnTransformer
* Logistic Regression Classifier

-- Model Features
The model predicts winning probability using:
* Batting Team
* Bowling Team
* City
* Runs Left
* Balls Left
* Wickets Remaining
* Current Run Rate
* Required Run Rate
* Target Score

-- Training Process
The training script:

1. Loads IPL datasets
2. Cleans and preprocesses data
3. Calculates match statistics
4. Encodes categorical data
5. Trains Logistic Regression model
6. Saves trained model as pipe.pkl

-- Future Improvements
* Add live IPL API integration
* Improve model accuracy
* Add Random Forest/XGBoost models
* Deploy on Heroku/Render
* Add match visualization dashboard

-- Author
* Developed by Ketakshi Koshti

-- License
* This project is for educational and learning purposes.