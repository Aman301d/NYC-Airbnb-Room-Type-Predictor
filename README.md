

# 🏙️ NYC Airbnb Room Type Predictor

## Machine Learning-Based Airbnb Room Classification

**Exploring New York City Airbnb listings through data analysis, machine learning, and interactive predictions.**

> **DATA → MACHINE LEARNING → CLASSIFICATION → PREDICTION**

An end-to-end machine-learning web application that predicts the room type of an Airbnb listing in New York City based on its location, pricing, availability, reviews, and host-related information.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Random_Forest-228B22?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
</p>

---

## ✨ Overview

New York City has a diverse Airbnb market, with listings that vary in location, price, availability, reviews, and accommodation type.

**NYC Airbnb Room Type Predictor** is a machine-learning project designed to explore these listing characteristics and predict the room category of an Airbnb property.

The application accepts listing information through an interactive web interface and uses a trained Scikit-learn classification pipeline to predict one of three categories:

- Entire home/apt
- Private room
- Shared room

The project brings together:

- A dataset containing New York City Airbnb listings.
- Exploratory Data Analysis and data preprocessing.
- Multiple machine-learning classification algorithms.
- An optimized Random Forest pipeline.
- A FastAPI backend for prediction requests.
- A browser-based frontend built with HTML, CSS, and JavaScript.
- Prediction probabilities displayed through an interactive interface.

The goal is to demonstrate how a complete machine-learning workflow can move beyond notebook experimentation and become an interactive web application.

## 🎯 The Core Idea

**Use Airbnb listing characteristics to predict the type of accommodation through a machine-learning-powered web application.**

Rather than stopping at model training, this project integrates the trained model into a backend API and connects it to a frontend where users can submit listing information and explore prediction results.

---

## 🖥️ Application Showcase

The following screenshots demonstrate the application interface, prediction output, and backend API testing workflow.

### 01. Application Homepage

The main interface where users enter Airbnb listing information.

![NYC Airbnb Predictor Homepage](./screenshots/homepage.png)

### 02. Prediction Result

The prediction screen displaying the predicted room category and probability information.

![NYC Airbnb Prediction Result](./screenshots/prediction-result.png)

### 03. API Documentation and Testing

The FastAPI Swagger interface used to inspect and test the prediction endpoint.

![NYC Airbnb FastAPI Test](./screenshots/api-test.png)

---

## 🚀 What Can the Application Do?

### 1. Collect Airbnb Listing Information

The frontend collects listing attributes used by the machine-learning model, including:

- Latitude and longitude.
- Price.
- Minimum nights.
- Number of reviews.
- Reviews per month.
- Calculated host listings count.
- Availability throughout the year.
- Neighbourhood group.
- Neighbourhood.

### 2. Process Inputs Through a Backend API

The frontend sends the submitted listing information to the FastAPI backend.

The backend:

- Receives the prediction request.
- Validates the submitted information.
- Organizes the input into the format expected by the model.
- Passes the input through the saved machine-learning pipeline.
- Returns the predicted room type and probability information.

### 3. Generate a Machine-Learning Prediction

The trained Random Forest pipeline classifies the Airbnb listing into one of three room categories.

The saved model is loaded from:

`Model_Pipeline.pkl`

This allows the application to use the trained pipeline without retraining the model whenever the backend starts.

### 4. Display Prediction Probabilities

The application displays the predicted room category along with probability scores for the available classes.

### 5. Explore Example Listings

Users can explore the interface using example listing information and see how the prediction workflow operates.

### 6. Test the Backend API

FastAPI provides interactive API documentation, allowing users to inspect and test the prediction endpoint through a browser.

---

## 🏗️ System Architecture

The application follows a frontend–backend–machine-learning architecture.

```mermaid
flowchart TD
    A["User"] --> B["HTML / CSS / JavaScript Frontend"]
    B -->|"HTTP POST /predict"| C["FastAPI Backend"]
    C --> D["Input Validation"]
    D --> E["Listing Data Preparation"]
    E --> F["Saved Scikit-learn Pipeline"]
    F --> G["Random Forest Classifier"]
    G --> H["Predicted Room Type"]
    G --> I["Class Probabilities"]
    H --> J["JSON API Response"]
    I --> J
    J --> B
    B --> K["Prediction Result Display"]
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| Presentation layer | Collects listing information and displays predictions |
| Frontend logic | Handles form submissions and API communication |
| API layer | Receives prediction requests through FastAPI |
| Data preparation | Structures input features for the trained pipeline |
| Machine-learning layer | Classifies listings using the saved model |
| Prediction output | Returns the predicted class and probability information |

### Request Lifecycle

When a user requests a prediction:

1. The user enters Airbnb listing details in the browser.
2. JavaScript collects the submitted values.
3. The frontend sends an HTTP POST request to `/predict`.
4. FastAPI receives the request.
5. The backend validates and prepares the input data.
6. The saved Scikit-learn pipeline processes the listing information.
7. The Random Forest classifier predicts the room category.
8. The backend generates the prediction response.
9. FastAPI returns the result as JSON.
10. The frontend displays the predicted category and probabilities.

---

## 🧠 Machine Learning Workflow

The machine-learning component was developed in the Jupyter notebook:

`NYC_Airbnb_Room_Type_Predictor.ipynb`

The trained pipeline is saved as:

`Model_Pipeline.pkl`

### 1. Model Development

The project explores and compares multiple classification algorithms:

- Logistic Regression.
- Decision Tree.
- Random Forest.
- Gradient Boosting.

### 2. Model Comparison

The models were evaluated using cross-validation accuracy and Macro F1-score.

| Algorithm | Cross-Validation Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 65.9% | 52.2% |
| Decision Tree | 78.2% | 64.8% |
| Random Forest | 84.9% | 73.4% |
| Gradient Boosting | 85.0% | 70.5% |

Random Forest was selected for further hyperparameter optimization, considering its overall classification performance and Macro F1-score.

### 3. Hyperparameter Optimization

RandomizedSearchCV was used to explore Random Forest hyperparameters.

The parameters included:

- `n_estimators`
- `max_depth`
- `min_samples_split`

Best parameters obtained:

| Parameter | Best Value |
|---|---|
| `n_estimators` | 100 |
| `max_depth` | None |
| `min_samples_split` | 2 |

### 4. Model Evaluation

The optimized pipeline was evaluated using a held-out test dataset.

| Evaluation Metric | Score |
|---|---:|
| Test Accuracy | 85.52% |
| Test Macro F1-Score | 74.11% |

A confusion matrix was also used to examine classification performance across the three room categories.

*These are the evaluation figures recorded in the project's existing model documentation.*

### Prediction Flow

```mermaid
flowchart LR
    A["Airbnb Listing Data"] --> B["Data Preprocessing"]
    B --> C["Feature Transformation"]
    C --> D["Random Forest Model"]
    D --> E["Room Type Prediction"]
    D --> F["Class Probabilities"]
    E --> G["Prediction Result"]
    F --> G
```

### Why Save the Pipeline?

Saving the complete preprocessing and modelling pipeline helps keep the transformations and prediction workflow together.

The application loads the serialized pipeline using Joblib and uses it to process new listing information.

This separates model development from application execution:

- **Notebook:** data analysis, experimentation, and model training.
- **Serialized pipeline:** stores the fitted preprocessing and classification workflow.
- **FastAPI:** loads the trained pipeline and exposes predictions.
- **Frontend:** provides an interactive interface for submitting listing information.

---

## 📊 Dataset

The project uses the **New York City Airbnb Open Data (2019)** dataset.

| Dataset Information | Details |
|---|---|
| Dataset | NYC Airbnb Open Data |
| Original file | `AB_NYC_2019.csv` |
| Records | 48,895 |
| Original features | 16 |
| Target variable | `room_type` |

### Target Classes

| Room Type | Description |
|---|---|
| Entire home/apt | Entire home or apartment |
| Private room | Private room within a property |
| Shared room | Shared accommodation |

### Features Used for Prediction

- Latitude.
- Longitude.
- Price.
- Minimum nights.
- Number of reviews.
- Reviews per month.
- Calculated host listings count.
- Availability throughout the year.
- Neighbourhood group.
- Neighbourhood.

---

## 🔍 Exploratory Data Analysis

Exploratory Data Analysis was performed using Pandas, Matplotlib, and Seaborn.

The analysis included:

- Dataset structure and statistical summaries.
- Missing value analysis.
- Room type distribution.
- Price distribution across room categories.
- Numerical feature distributions.
- Neighbourhood group distribution.
- Correlation heatmap.
- Geographical distribution of Airbnb listings.

These steps helped explore the dataset and understand the characteristics of the Airbnb market before model development.

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

1. Removed irrelevant columns, such as listing IDs, names, host IDs, and last review dates.
2. Handled missing values in `reviews_per_month` by filling them with zero.
3. Capped extreme values in price and minimum nights using the 99th percentile.
4. Separated the input features and target variable.
5. Split the dataset into training and testing sets using stratified sampling.
6. Created separate preprocessing pipelines for numerical and categorical features.

### Numerical Features

- Median imputation.
- StandardScaler normalization.

### Categorical Features

- Most frequent value imputation.
- OneHotEncoder with unknown-category handling.

A **ColumnTransformer** was used to combine the numerical and categorical preprocessing pipelines.

---

## 🧩 Technology Stack

| Technology | Role in the Project |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine-learning models and pipelines |
| Random Forest | Final classification algorithm |
| RandomizedSearchCV | Hyperparameter optimization |
| Joblib | Saving and loading the trained pipeline |
| FastAPI | Backend API development |
| Pydantic | Request validation |
| Uvicorn | Running the FastAPI application |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| JavaScript | Form handling and API communication |
| Jupyter Notebook | Model development and experimentation |
| VS Code | Development environment |

---

## 📁 Project Structure

```text
NYC-Airbnb-Room-Type-Predictor/
│
├── screenshots/
│   ├── homepage.png
│   ├── prediction-result.png
│   └── api-test.png
│
├── Model_Pipeline.pkl
│   └── Trained machine-learning pipeline
│
├── NYC_Airbnb_Room_Type_Predictor.ipynb
│   └── Data analysis and model development
│
├── main.py
│   └── FastAPI backend and prediction endpoint
│
├── index.html
│   └── Main web application interface
│
├── style.css
│   └── Frontend styling
│
├── script.js
│   └── Form handling and API communication
│
├── requirements.txt
│   └── Python dependencies
│
├── the_build_line_guide.html
│   └── Project development guide
│
└── README.md
    └── Project documentation
```

---

## 🔌 Backend API

The backend is powered by FastAPI.

### Available Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Checks API availability |
| POST | `/predict` | Predicts the Airbnb room type |

### Prediction Endpoint

**POST** `/predict`

The endpoint accepts structured Airbnb listing information and returns the predicted room category along with probability information.

### Interactive API Documentation

After starting the backend, open:

[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

FastAPI's Swagger UI allows users to:

- Inspect the available endpoints.
- View the prediction request schema.
- Submit test listing information.
- Inspect the JSON prediction response.

---

## ⚙️ Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

- Python installed.
- VS Code or another code editor.
- A web browser.
- Project files downloaded or cloned from GitHub.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/NYC-Airbnb-Room-Type-Predictor.git
```

### 2. Navigate to the Project Directory

```bash
cd NYC-Airbnb-Room-Type-Predictor
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Start the FastAPI Backend

In the first terminal, run:

```bash
python -m uvicorn main:app --reload
```

The backend should be available at:

```text
http://127.0.0.1:8000
```

### 6. Start the Frontend

Open a second terminal in the same project directory and run:

```bash
python -m http.server 5500
```

### 7. Open the Application

Visit:

```text
http://127.0.0.1:5500/index.html
```

Keep both terminal processes running while using the application.

### 8. Make a Prediction

1. Open the application in your browser.
2. Enter the Airbnb listing details.
3. Submit the form.
4. The frontend sends the listing information to the FastAPI backend.
5. The backend runs the saved machine-learning pipeline.
6. The predicted room type and probabilities are returned.
7. The frontend displays the prediction result.

---

## 📦 Python Dependencies

The project dependencies are listed in:

`requirements.txt`

Install them using:

```bash
python -m pip install -r requirements.txt
```

The `requirements.txt` file is the source of truth for the package versions used by this project.

---

## 🧪 Example API Request

The following fields illustrate the general input features used by the model. The exact field names, data types, and allowed categorical values should be taken from the live FastAPI `/docs` request schema.

```json
{
  "latitude": 40.7128,
  "longitude": -74.0060,
  "price": 150,
  "minimum_nights": 2,
  "number_of_reviews": 25,
  "reviews_per_month": 1.5,
  "calculated_host_listings_count": 2,
  "availability_365": 180,
  "neighbourhood_group": "Manhattan",
  "neighbourhood": "Harlem"
}
```

The values above are illustrative only. Use the actual API schema and model's expected categories when testing your application.

---

## 🔐 Security and Responsible Use

This project is intended for educational, experimental, and portfolio demonstration.

- Do not commit API keys, passwords, or private credentials.
- Do not include confidential or personally identifiable information.
- Check the dataset's original licence before redistributing it.
- Treat model predictions as estimates rather than guaranteed classifications.
- Be aware that model predictions depend on the quality and limitations of the training dataset.
- Avoid using predictions as the sole basis for financial or business decisions.

---

## ⚖️ Current Scope and Limitations

The project demonstrates an end-to-end machine-learning classification application.

Current considerations:

- Predictions depend on the features supplied by the user.
- The model was trained using a particular dataset and may not generalize to every Airbnb listing.
- Neighbourhood and market characteristics can change over time.
- Prediction probabilities are model outputs, not guarantees of correctness.
- The application currently uses a local backend address for frontend communication.
- The saved model pipeline should be loaded with a compatible Scikit-learn environment.

---

## 🛣️ Future Enhancements

Potential directions for extending the project include:

- Deploy the application for public access.
- Add interactive geographical visualizations of Airbnb listings.
- Include more detailed model evaluation reports.
- Explore additional classification algorithms.
- Add feature-importance and model-explainability visualizations.
- Improve input validation and error handling.
- Add automated tests for the API and frontend.
- Improve accessibility and responsive design.
- Track model and dataset versions.

---

## 🎓 Engineering Concepts Demonstrated

This project brings together practical concepts from machine learning and full-stack development:

- Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Supervised machine-learning classification.
- Logistic Regression and Decision Tree modelling.
- Random Forest and Gradient Boosting.
- Scikit-learn Pipelines.
- ColumnTransformer.
- OneHotEncoder and StandardScaler.
- Hyperparameter tuning with RandomizedSearchCV.
- Model evaluation using Accuracy and Macro F1-score.
- Model serialization with Joblib.
- REST API development using FastAPI.
- Pydantic request validation.
- Frontend/backend integration.
- HTTP requests and JSON data exchange.
- Interactive prediction visualization.

---

## 👨‍💻 About the Project

**NYC Airbnb Room Type Predictor** is an end-to-end machine-learning classification project built to explore New York City's Airbnb listing data.

It combines data analysis, machine-learning model development, hyperparameter optimization, API development, and frontend integration into one application.

The project demonstrates more than model training: it showcases how a trained classification pipeline can be saved, connected to a backend API, and presented through an interactive web interface.

### The Goal

**Transform Airbnb listing data into an interactive machine-learning prediction experience.**

---

**🏙️ NYC Airbnb Room Type Predictor**

*From Airbnb data to machine-learning predictions.*

Built with Python · Scikit-learn · Random Forest · Pandas · FastAPI · HTML · CSS · JavaScript

---

⭐ If you find this project interesting, consider giving the repository a star!

