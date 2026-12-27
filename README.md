# 🚗 Car Price Predictor

An end-to-end Machine Learning web application that estimates the resale price of used cars based on vehicle specifications using Linear Regression and Flask.

The application provides an interactive interface where users can enter car details and receive an estimated selling price in Indian Rupees (₹).

## 📸 Application Preview

### Homepage
<img width="543" height="458" alt="homepage png" src="https://github.com/user-attachments/assets/0d14e5fe-8668-4264-9cb1-a1821b05380e" />


### Price Prediction Result
<img width="549" height="453" alt="prediction png" src="https://github.com/user-attachments/assets/95709781-44c8-449b-b9f7-b40c782338f4" />



## 📌 Project Overview

Determining the resale value of a used car can be challenging because multiple factors influence its price, including the manufacturer, model, purchase year, fuel type and distance travelled.

This project uses historical car listings from Quikr to build a machine learning model that estimates used car prices.

It covers the complete machine learning workflow, from data cleaning and feature engineering to model training and integration with a web application.

## ✨ Features

- Interactive car price prediction interface
- Dynamic company-wise car model selection
- Data cleaning and preprocessing
- Categorical feature encoding using One-Hot Encoding
- Automated preprocessing using Scikit-learn pipelines
- Linear Regression model
- Model serialization using Pickle
- Flask backend integration
- Asynchronous predictions without page reloads

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Algorithm | Linear Regression |
| Feature Encoding | OneHotEncoder |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Template Engine | Jinja2 |
| Model Serialization | Pickle |
| Development Environment | VS Code, Jupyter Notebook |

## 📊 Dataset

The project uses the Quikr Car Dataset containing information about used cars and their listed prices.

The cleaned dataset contains 816 records.

| Feature | Description |
|---------|-------------|
| name | Car model |
| company | Car manufacturer |
| year | Year of the car |
| kms_driven | Total kilometres travelled |
| fuel_type | Type of fuel used |
| Price | Listed selling price (target variable) |

## 🔍 Data Preprocessing

The following preprocessing steps were performed:

- Removed invalid year entries.
- Converted numerical columns into appropriate data types.
- Removed commas and units from kilometres driven.
- Handled missing fuel type values.
- Removed invalid price entries.
- Filtered extreme price outliers.
- Encoded categorical features using OneHotEncoder.

## ⚙️ Machine Learning Workflow

1. Load the raw dataset.
2. Clean and preprocess the data.
3. Separate input features and target variable.
4. Split the dataset into training and testing sets.
5. Apply One-Hot Encoding to categorical features.
6. Create a Scikit-learn preprocessing pipeline.
7. Train the Linear Regression model.
8. Evaluate the model using the R² score.
9. Save the trained pipeline using Pickle.
10. Integrate the saved model with Flask.

## 📈 Model Performance

| Parameter | Value |
|-----------|-------|
| Algorithm | Linear Regression |
| Training Data | 80% |
| Testing Data | 20% |
| Evaluation Metric | R² Score |
| Best Observed R² Score | 0.8415 |
| Random State | 652 |

The notebook evaluates 1,000 different train-test splits and selects the highest-scoring split.

The reported score represents the best observed result and may overestimate performance on unseen data. Cross-validation and an independent test set are planned for more reliable evaluation.

## 🏗️ Project Architecture

```mermaid
graph TD
    A[User Input] --> B[Web Interface]
    B --> C[Flask Backend]
    C --> D[Data Preprocessing]
    D --> E[Linear Regression Model]
    E --> F[Price Prediction]
    F --> G[Display Result]
```

## 📁 Project Structure

```text
Car-Price-Predictor/
├── data/
│   ├── Cleaned_car.csv
│   └── quikr_car.csv
├── models/
│   └── LinearRegressionModel.pkl
├── notebooks/
│   └── car-prediction.ipynb
├── static/
│   └── css/
│       └── style.css
├── templates/
│   └── index.html
├── .gitignore
├── application.py
├── README.md
└── requirements.txt
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/gulatiplaksha/Car-Price-Predictor.git
```

### 2. Navigate to the project directory

```bash
cd Car-Price-Predictor
```

### 3. Create a virtual environment

```bash
py -m venv venv
```

### 4. Activate the virtual environment on Windows

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
python -m pip install Flask==3.1.3 numpy==2.4.6 pandas==3.0.3 scikit-learn==1.9.0
```

The development environment uses Python 3.14.5.

### 6. Run the Flask application

```bash
python application.py
```

### 7. Open the application

Visit the following URL in your browser:

http://127.0.0.1:5000/

Only load the serialized model if you trust its source.

## 🖥️ How to Use

1. Select the car manufacturer.
2. Select the corresponding car model.
3. Select the year of purchase.
4. Select the fuel type.
5. Enter the total kilometres travelled.
6. Click **Predict Price**.
7. View the estimated resale price.

## 📝 Sample Prediction

| Input | Value |
|-------|-------|
| Company | Maruti |
| Model | Maruti Suzuki Swift |
| Year | 2019 |
| Kilometres Driven | 100 |
| Fuel Type | Petrol |

**Estimated Price: ₹4,90,821.20**

This example is based on the prediction recorded in the training notebook.

## 💡 Key Learnings

- Handling real-world uncleaned datasets
- Feature engineering and categorical encoding
- Implementing Linear Regression
- Understanding model evaluation metrics
- Building reusable machine learning pipelines
- Saving and loading trained models
- Connecting machine learning models with web applications
- Frontend and backend communication using JavaScript and Flask
- Version control using Git and GitHub

## 🔮 Future Improvements

- Implement Random Forest and XGBoost regressors.
- Compare multiple machine learning algorithms.
- Perform cross-validation and hyperparameter tuning.
- Evaluate predictions using MAE and RMSE.
- Incorporate additional features such as ownership history, transmission type and vehicle condition.
- Add prediction intervals.
- Improve input validation and error handling.
- Redesign the user interface.
- Deploy the application on a cloud platform.

## ⚠️ Limitations

The model is trained on historical car listings and does not account for current market conditions, accident history, maintenance records or the physical condition of individual vehicles.

Predictions should be treated as approximate estimates.

## 🙏 Acknowledgements

- CampusX for educational guidance and the Car Price Predictor tutorial.
- Quikr Car Dataset for the historical vehicle listings.
- Scikit-learn and Flask documentation.

## 👩‍💻 Author

**Plaksha Gulati**

Computer Science Undergraduate

The LNM Institute of Information Technology (LNMIIT)

[GitHub Profile](https://github.com/gulatiplaksha)
