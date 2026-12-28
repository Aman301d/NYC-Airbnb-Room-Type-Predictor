# 🏙️ NYC Airbnb Room Type Predictor

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Random_Forest-228B22?style=for-the-badge](https://img.shields.io/badge/Random_Forest-228B22?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/Pandas-150458?style=for-the-badge\&logo=pandas\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" /> \</p>


### Predicting Airbnb Listing Categories with Machine Learning

Understanding the relationship between location, pricing, availability, and host activity through machine learning.

**DATA → MACHINE LEARNING → PREDICTION → VISUALIZATION**

An end-to-end Machine Learning application that predicts the room type of New York City Airbnb listings using listing characteristics and a trained classification pipeline.

**Python · Scikit-learn · Random Forest · Pandas · FastAPI · HTML5 · CSS3 · JavaScript**

---

## ✨ Overview

New York City has thousands of Airbnb listings, offering different types of accommodation, from entire apartments to private and shared rooms.

The type of accommodation available in a listing can be associated with several factors, including its geographical location, nightly price, minimum stay requirements, availability, reviews, and host activity.

**NYC Airbnb Room Type Predictor** is a Machine Learning project developed to explore these relationships through data analysis and classification.

The application accepts structured information about an Airbnb listing, sends it to a Python backend, and uses a trained Scikit-learn model to predict its room category.

The project brings together:

- A trained Machine Learning classification pipeline.
- A browser-based frontend developed using HTML, CSS, and JavaScript.
- A FastAPI backend that exposes a prediction endpoint.
- An Airbnb listing dataset containing New York City accommodation information.
- An interactive prediction interface with visual probability representations.
- A supporting project guide explaining the development process.

The goal is to demonstrate how a Machine Learning model can be developed, optimized, saved, integrated into an API, and presented through an interactive web application.

## 🎯 The Core Idea

Transform Airbnb listing information into a room type prediction through a complete Machine Learning web application.

Rather than stopping at model training inside a Jupyter Notebook, this project takes the next step: integrating the trained model into a backend API and connecting it to a user-friendly frontend.

## 🖥️ Application Showcase

The following screenshots demonstrate the application's interface, prediction output, and backend API testing workflow.

### 01. Application Homepage

The main interface where users enter Airbnb listing information, including geographical location, pricing, availability, reviews, and host details.

**NYC Airbnb Predictor Homepage**

![Homepage](./screenshots/homepage.png)

### 02. Prediction Result

The prediction screen displays the most likely room category along with probability scores for the available room types.

The application also uses animated building visualizations to represent the prediction results.

**NYC Airbnb Prediction Result**

![Prediction Result](screenshots/prediction-result.png)

### 03. API Documentation and Test

The FastAPI Swagger interface allows users to inspect the prediction endpoint, submit listing information, and examine the JSON response returned by the backend.

**NYC Airbnb FastAPI API Test**

![API Test](screenshots/api-test.png)

---

## 🚀 What Can This Application Do?

### 1. Collect Airbnb Listing Information

The frontend collects the input attributes required by the Machine Learning model.

**Location Information**
- Latitude
- Longitude
- Neighbourhood group (Borough)
- Neighbourhood

**Pricing and Availability**
- Price per night
- Minimum nights required
- Availability throughout the year

**Reviews and Host Information**
- Total number of reviews
- Reviews per month
- Number of listings managed by the host

### 2. Process Inputs Through a Backend API

The frontend sends the submitted listing information to the FastAPI backend as a structured JSON request.

The backend:

- Receives the prediction request.
- Validates the submitted fields using Pydantic.
- Organizes the input into a Pandas DataFrame.
- Passes the input to the saved Machine Learning pipeline.
- Generates a room type prediction.
- Calculates prediction probabilities for each class.
- Returns the results as a JSON response.

### 3. Generate a Machine Learning Prediction

The trained Scikit-learn pipeline processes the listing information and predicts one of three room categories:

| Room Type | Description |
|---|---|
| Entire home/apt | Entire home or apartment |
| Private room | Private room within a property |
| Shared room | Shared accommodation |

The model is loaded from `Model_Pipeline.pkl`, allowing the backend to generate predictions without retraining the model whenever the application starts.

### 4. Display Prediction Probabilities

In addition to the predicted room category, the backend returns probability values for the three classes.

The frontend uses these values to display the prediction distribution through visual indicators and building animations.

### 5. Explore Example Listings

The application includes sample listing information that users can load into the form to explore the prediction functionality.

### 6. Explore and Test the API

FastAPI automatically generates interactive API documentation, making it possible to inspect and test the prediction endpoint through a browser.

---

## 🏗️ System Architecture

The project follows a frontend–backend–machine-learning architecture.

### Architecture Layers

| Layer | Responsibility |
|---|---|
| Presentation Layer | Collects listing information and displays predictions |
| Frontend Logic | Handles form submissions and API communication |
| API Layer | Receives requests and exposes the prediction endpoint |
| Validation Layer | Validates incoming data using Pydantic |
| Data Preparation | Structures prediction inputs using Pandas |
| Machine Learning Layer | Generates predictions using the saved pipeline |
| Response Layer | Returns predicted classes and probabilities |

### Request Lifecycle

When a user requests a prediction:

1. The user enters Airbnb listing information in the browser.
2. JavaScript collects the submitted form values.
3. The frontend sends an HTTP POST request to `/predict`.
4. FastAPI receives the request.
5. Pydantic validates the submitted information.
6. The backend creates a Pandas DataFrame using the expected feature columns.
7. The saved Scikit-learn pipeline processes the input.
8. The model predicts the room category.
9. The model generates class probability values.
10. FastAPI returns the prediction as JSON.
11. JavaScript processes the response.
12. The frontend displays the predicted room type and probability visualizations.

### Application Flow

```text
       USER INPUT
           |
           v
    HTML / CSS / JS
           |
           v
     JAVASCRIPT FETCH
           |
           v
      FASTAPI BACKEND
           |
           v
    PYDANTIC VALIDATION
           |
           v
     PANDAS DATAFRAME
           |
           v
   TRAINED ML PIPELINE
           |
           v
    ROOM TYPE PREDICTION
           |
           v
   CLASS PROBABILITIES
           |
           v
       JSON RESPONSE
           |
           v
    FRONTEND VISUALIZATION
```

---

## 🧠 Machine Learning Workflow

The Machine Learning component was developed in the Jupyter Notebook:

`NYC_Airbnb_Room_Type_Predictor.ipynb`

The trained model is saved as:

`Model_Pipeline.pkl`

### Model Integration

The application uses a Scikit-learn Pipeline with a Random Forest classification model.

The complete trained pipeline is serialized using Joblib and loaded by the FastAPI application.

This separates model development from application execution:

- **Jupyter Notebook:** Data exploration, preprocessing, model training, comparison, and evaluation.
- **Serialized Pipeline:** Stores the fitted preprocessing and prediction workflow.
- **FastAPI:** Loads the saved model and exposes predictions through an API.
- **Frontend:** Provides a user-facing interface to submit listing information and view results.

### Why Save the Complete Pipeline?

Saving the complete preprocessing and prediction pipeline keeps the fitted transformations and classifier together.

This helps ensure that incoming data follows the same preprocessing workflow used during model training.

It also allows the backend to load the trained model directly instead of repeating the training process whenever the application starts.

---

## 📊 Dataset

The project uses the **New York City Airbnb Open Data (2019)** dataset.

**Dataset:** `AB_NYC_2019.csv`

The dataset contains information about Airbnb listings in New York City, including geographical location, prices, reviews, availability, and room categories.

### Target Variable

`room_type`

The model predicts one of the following categories:

- Entire home/apt
- Private room
- Shared room

### Features Used for Prediction

| Feature | Description |
|---|---|
| Latitude | Geographical latitude of the listing |
| Longitude | Geographical longitude of the listing |
| Price | Nightly listing price |
| Minimum nights | Minimum nights required for a booking |
| Number of reviews | Total listing reviews |
| Reviews per month | Average monthly reviews |
| Calculated host listings count | Number of listings managed by the host |
| Availability 365 | Available days throughout the year |
| Neighbourhood group | NYC borough |
| Neighbourhood | Specific neighbourhood |

### Dataset Considerations

- The dataset is used for educational Machine Learning experimentation.
- Listing information reflects the dataset's collection period.
- Predictions depend on the quality and limitations of the training data.
- The model does not represent live Airbnb inventory or current accommodation prices.

---

## 🔍 Exploratory Data Analysis

The dataset was explored using Pandas, Matplotlib, and Seaborn.

The analysis focused on understanding the distribution of Airbnb listings and identifying patterns in the features used for classification.

Key analysis areas included:

- Dataset structure and statistical summaries.
- Missing value analysis.
- Room type distribution.
- Price distribution across room categories.
- Numerical feature distributions.
- Neighbourhood group distribution.
- Correlation analysis.
- Geographical distribution of Airbnb listings.

---

## ⚙️ Data Preprocessing

Data preprocessing was performed to prepare the dataset for Machine Learning.

The workflow included:

1. Removing irrelevant columns that were not required for prediction.
2. Handling missing values in relevant features.
3. Managing extreme values in numerical variables.
4. Separating independent variables and the target variable.
5. Splitting the dataset into training and testing sets using stratified sampling.
6. Building separate preprocessing pipelines for numerical and categorical features.

### Preprocessing Techniques

**Numerical Features**

- Median imputation.
- StandardScaler normalization.

**Categorical Features**

- Most frequent value imputation.
- OneHotEncoder with unknown-category handling.

A `ColumnTransformer` was used to combine the numerical and categorical preprocessing workflows.

---

## 🤖 Model Development

Four classification algorithms were evaluated during model development.

| Algorithm | Cross-Validation Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 65.9% | 52.2% |
| Decision Tree | 78.2% | 64.8% |
| Random Forest | 84.9% | 73.4% |
| Gradient Boosting | 85.0% | 70.5% |

Random Forest was selected for further hyperparameter optimization using `RandomizedSearchCV`, with Macro F1 as the scoring metric.

### Hyperparameter Optimization

The following parameters were explored:

- `n_estimators`
- `max_depth`
- `min_samples_split`

Best parameters obtained:

| Parameter | Value |
|---|---|
| n_estimators | 100 |
| max_depth | None |
| min_samples_split | 2 |

---

## 📈 Model Performance

The optimized Random Forest pipeline was evaluated on a held-out test dataset.

| Evaluation Metric | Score |
|---|---:|
| Test Accuracy | 85.52% |
| Test Macro F1-Score | 74.11% |

Additional evaluation included a confusion matrix to examine classification performance across the three room categories.

These results represent the model's performance on the evaluation dataset and do not guarantee equivalent performance on new or live Airbnb listings.

---

## 🧩 Technology Stack

| Technology | Role in the Project |
|---|---|
| Python | Core programming language |
| Scikit-learn | Machine Learning pipeline and classification |
| Random Forest | Room type classification algorithm |
| Pandas | Data manipulation and prediction input preparation |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Joblib | Saving and loading the trained model |
| FastAPI | Backend API and request handling |
| Pydantic | Request-data validation |
| Uvicorn | ASGI server |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| JavaScript | Form handling and API communication |
| Jupyter Notebook | Model development and experimentation |

---

## 📁 Project Structure

```text
NYC-Airbnb-Room-Type-Predictor/
│
├── screenshots/
│   ├── api-test.png
│   ├── homepage.png
│   └── prediction-result.png
│
├── Model_Pipeline.pkl
│   └── Trained Machine Learning pipeline
│
├── NYC_Airbnb_Room_Type_Predictor.ipynb
│   └── Data analysis, preprocessing, and model development
│
├── index.html
│   └── Main web application interface
│
├── main.py
│   └── FastAPI backend and prediction endpoint
│
├── requirements.txt
│   └── Python dependencies with pinned versions
│
├── script.js
│   └── Form handling and backend API communication
│
├── style.css
│   └── Frontend styling and responsive design
│
├── the_build_line_guide.html
│   └── Interactive guide explaining the project development workflow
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
| GET | `/` | Root endpoint and API availability check |
| POST | `/predict` | Accepts listing information and returns a room type prediction |

### Prediction Endpoint

`POST /predict`

The endpoint accepts structured Airbnb listing information and returns:

- Predicted room type.
- Probability values for the available room categories.

### Interactive API Documentation

After starting the backend, open:

```text
http://127.0.0.1:8000/docs
```

FastAPI's Swagger UI allows users to:

- Inspect the prediction endpoint.
- View the request schema.
- Submit test listing information.
- Examine the JSON response.

---

## ⚙️ Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

- Python installed.
- VS Code or another code editor.
- A web browser.
- Project files downloaded or cloned from GitHub.

### 1. Get the Project

Clone the repository:

```bash
git clone https://github.com/your-username/NYC-Airbnb-Room-Type-Predictor.git
```

Navigate to the project directory:

```bash
cd NYC-Airbnb-Room-Type-Predictor
```

Alternatively, download the repository as a ZIP file and extract it.

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

Open a terminal in the project directory and run:

```bash
python -m pip install -r requirements.txt
```

### 4. Start the FastAPI Backend

In the first terminal, run:

```bash
python -m uvicorn main:app --reload
```

The backend should be available at:

```text
http://127.0.0.1:8000
```

Open the API documentation at:

```text
http://127.0.0.1:8000/docs
```

### 5. Start the Frontend

Open a second terminal in the same project directory and run:

```bash
python -m http.server 5500
```

### 6. Open the Application

Visit:

```text
http://127.0.0.1:5500/index.html
```

Keep both terminal processes running while using the application.

### 7. Make a Prediction

1. Open the application in your browser.
2. Enter the required Airbnb listing information.
3. Alternatively, load one of the example listings.
4. Submit the form.
5. The frontend sends the information to the FastAPI backend.
6. The backend runs the saved Machine Learning pipeline.
7. The predicted room type and probability values are returned.
8. The frontend displays the prediction results.

---

## 📦 Python Dependencies

The project's `requirements.txt` specifies the following package versions:

```text
fastapi==0.115.6
uvicorn[standard]==0.34.0
pydantic==2.10.4
pandas==2.2.3
scikit-learn==1.6.1
joblib==1.4.2
```

Install all dependencies using:

```bash
python -m pip install -r requirements.txt
```

**Compatibility note:** The serialized Scikit-learn model should be loaded using a compatible Scikit-learn environment. Changing package versions can introduce model-loading or prediction compatibility issues.

---

## 🧪 Example API Request

The following is an illustrative request for the `/predict` endpoint.

```json
{
  "latitude": 40.7484,
  "longitude": -73.9857,
  "price": 120,
  "minimum_nights": 2,
  "number_of_reviews": 84,
  "reviews_per_month": 2.3,
  "calculated_host_listings_count": 1,
  "availability_365": 210,
  "neighbourhood_group": "Manhattan",
  "neighbourhood": "Midtown"
}
```

The API returns a JSON response containing the predicted room type and probability values.

The example values are illustrative. The actual API schema and model's expected categorical values should be followed when submitting requests.

---

## 🔐 Security, Privacy, and Responsible Use

This project is intended for educational and portfolio demonstration.

- Do not commit API keys, passwords, or private credentials.
- Verify dataset licensing before redistributing the original dataset.
- Do not treat predictions as guaranteed classifications of real-world listings.
- Predictions depend on the training dataset and modelling decisions.
- The model does not access live Airbnb listing information.
- Avoid using the predictions as the sole basis for accommodation or financial decisions.

## ⚖️ Current Scope and Limitations

The application demonstrates an end-to-end Machine Learning workflow, but it has certain limitations:

- The model is trained using historical Airbnb listing data.
- The predictions may not represent current market conditions.
- Model performance depends on the quality and distribution of the training data.
- Unseen neighbourhoods or unusual listing characteristics may affect prediction reliability.
- Probability scores are model estimates, not guarantees of correctness.
- The frontend currently expects the backend at `http://127.0.0.1:8000`, so public deployment requires updating the API configuration.
- The application does not connect to Airbnb's live listing database.

---

## 🛣️ Future Enhancements

Potential directions for extending the project include:

- Public deployment of the frontend and backend.
- Interactive geographical visualizations of Airbnb listings.
- Additional model experimentation and performance improvements.
- Feature-importance and model-explainability visualizations.
- Improved input validation and error handling.
- Automated backend API testing.
- More detailed prediction explanations.
- Integration with updated Airbnb datasets.

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis and data preprocessing.
- Building and comparing classification algorithms.
- Developing Scikit-learn preprocessing pipelines.
- Combining numerical and categorical transformations using ColumnTransformer.
- Random Forest classification.
- Hyperparameter optimization using RandomizedSearchCV.
- Model evaluation using Accuracy and Macro F1-Score.
- Saving and loading trained pipelines using Joblib.
- Building REST APIs using FastAPI.
- Validating API requests using Pydantic.
- Integrating Python Machine Learning models with HTML, CSS, and JavaScript.
- Working with JSON requests and responses.
- Creating interactive prediction visualizations.
- Developing an end-to-end Machine Learning web application.

---

## 📖 The Build Line

The project also includes an interactive development guide:

`the_build_line_guide.html`

This guide explains the journey from raw data to a working Machine Learning application, covering the major stages of development and integration.

It provides an additional way to understand how the individual project components fit together.

---

## 👨‍💻 About the Project

**NYC Airbnb Room Type Predictor** is an end-to-end Machine Learning classification project developed to explore Airbnb listing characteristics and predict accommodation categories.

It connects a trained Scikit-learn pipeline to a FastAPI backend and an interactive browser-based frontend, creating a complete workflow from user input to model-generated predictions.

The project demonstrates more than model training: it showcases how to preprocess data, compare algorithms, optimize a classifier, save a trained pipeline, expose it through an API, and integrate it into a functional web application.

### The Goal

Turn Airbnb listing data into meaningful Machine Learning predictions through an interactive and accessible web application.

---

🏙️ **NYC Airbnb Room Type Predictor**

*From Airbnb listing data to Machine Learning predictions.*

Built with Python · Scikit-learn · Random Forest · Pandas · FastAPI · HTML · CSS · JavaScript

---

⭐ If you find this project interesting, consider giving the repository a star!
