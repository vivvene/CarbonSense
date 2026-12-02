# 🌱 CarbonSense
### *Measure less. Understand more. Act smarter.*

<p align="center">
  <img src="https://img.shields.io/badge/CarbonSense-Sustainability%20Platform-278653?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Random%20Forest-3A8D5D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Prototype-6B9B78?style=for-the-badge" />
</p>

CarbonSense is a web-based carbon footprint monitoring and analysis platform designed to help individuals and educational institutions understand their environmental impact through electricity consumption tracking, carbon emission calculations, data visualization, and predictive analytics.

The platform combines a carbon footprint calculator, campus-level monitoring, simulated sensor data, and machine-learning-based electricity forecasting in one application.

---

## 🌿 Problem Statement

Carbon emissions are often difficult to understand and monitor because consumption data is scattered, environmental impact is not always visible, and users lack accessible tools to identify patterns and make informed decisions.

CarbonSense addresses this challenge by converting electricity and activity data into understandable carbon metrics, visual dashboards, and actionable sustainability insights.

## 💡 Key Features

### 1. Individual Carbon Footprint Calculator
- Calculate carbon emissions based on user activity.
- Estimate emissions from electricity consumption and transportation.
- Display calculated carbon footprint in kg CO₂.

### 2. Campus Monitoring Dashboard
- Monitor campus electricity consumption.
- View consumption and carbon emission statistics.
- Analyze historical readings across three time ranges:
  - Last 24 Hours
  - Last 7 Days
  - Last 30 Days
- Visualize consumption trends through graphs and charts.

### 3. Sensor-Based Monitoring
- Store and retrieve electricity sensor readings.
- Generate simulated real-time readings.
- Generate historical simulated readings for analysis and forecasting.
- Maintain timestamps and data-source information for readings.

**Note:** Sensor readings in the current prototype are simulated. The backend supports an `iot` source designation, but this project does not claim deployment of physical IoT hardware.

### 4. Carbon Analytics
- Calculate total electricity consumption.
- Estimate associated carbon emissions.
- Analyze average, maximum, and minimum consumption.
- Present campus-level environmental statistics.

### 5. Machine Learning-Based Forecasting
CarbonSense integrates a separate Python-based ML service to forecast campus electricity consumption for the next 24 hours.

The forecasting pipeline uses:
- Random Forest Regression.
- Time-based features such as hour and day of the week.
- Previous-hour consumption (`lag_1`).
- Previous-day consumption (`lag_24`).
- Previous 24-hour average consumption (`rolling_24`).
- Recursive multi-step prediction for generating a 24-hour forecast.

**Training data disclaimer:** The current model is trained using a generated synthetic dataset representing hourly campus electricity consumption over 30 days. It is intended for prototype development and demonstration, not as a validated model of actual campus energy usage.

Forecasting requires at least 24 consecutive, complete hourly observations. The backend currently identifies a complete hour using 60 sensor readings.

### 6. Sustainability Recommendations and What-If Analysis
- Present sustainability-oriented recommendations.
- Help users understand the potential impact of consumption changes.
- Support more informed energy-use decisions.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Machine Learning | Python, Scikit-learn |
| Data Processing | Pandas, NumPy |
| ML API | FastAPI, Uvicorn |
| API Communication | REST APIs, HTTP Requests |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

CarbonSense follows a modular architecture consisting of three main components:

**1. Frontend**
- Provides the user interface.
- Displays calculators, dashboards, charts, and forecasts.
- Communicates with the backend through API requests.

**2. Backend**
- Built using Node.js and Express.js.
- Handles carbon calculations and sensor operations.
- Stores and retrieves readings through MongoDB.
- Aggregates hourly electricity consumption.
- Communicates with the ML forecasting service.

**3. Machine Learning Service**
- Built using Python and FastAPI.
- Loads the trained Random Forest model.
- Accepts historical electricity readings.
- Returns the next 24 hours of predicted consumption.

### Forecasting Workflow

```text
Simulated / Recorded Sensor Readings
                 |
                 v
          MongoDB Database
                 |
                 v
       Hourly Data Aggregation
                 |
                 v
        Node.js Backend API
                 |
                 v
          FastAPI ML Service
                 |
                 v
       Random Forest Regressor
                 |
                 v
       Next 24-Hour Forecast
                 |
                 v
          Campus Dashboard
```

---

## 📂 Project Structure

```text
CarbonSense/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── config/
│   ├── data/
│   └── server.js
│
├── frontend/
│
├── ml/
│   ├── data/
│   ├── models/
│   ├── main.py
│   ├── train.py
│   ├── predict.py
│   ├── test_api.py
│   ├── requirements.txt
│   └── README.md
│
└── README.md
```

---

## ⚙️ Machine Learning Setup

The ML service is maintained separately from the Node.js backend.

### 1. Navigate to the ML directory

```bash
cd ml
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Train the forecasting model

```bash
python train.py
```

This generates a synthetic electricity-consumption dataset and saves the trained model under:

```text
ml/
├── data/
│   └── synthetic_electricity.csv
└── models/
    └── forecast_model.pkl
```

### 4. Start the ML service

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The service will be available at:

```text
http://localhost:8000
```

FastAPI interactive API documentation:

```text
http://localhost:8000/docs
```

The backend must be configured with `ML_SERVICE_URL` pointing to the running ML service.

---

## 🔌 API Documentation

The following endpoints are exposed by the backend.

### Carbon Calculation

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/carbon/calculate` | Calculate carbon emissions |

### Sensor Operations

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/sensors/` | Save a sensor reading |
| POST | `/api/sensors/simulate` | Generate simulated readings |
| POST | `/api/sensors/generate-history/:campusId` | Generate historical simulated readings |
| GET | `/api/sensors/:campusId` | Retrieve campus sensor readings |
| GET | `/api/sensors/analytics/:campusId` | Retrieve campus consumption and carbon analytics |
| GET | `/api/sensors/hourly/:campusId` | Retrieve hourly electricity consumption |
| GET | `/api/sensors/forecast/:campusId` | Generate a 24-hour electricity forecast |

### Useful Query Parameters

**Campus readings**

```text
GET /api/sensors/TIU_001?range=24h
GET /api/sensors/TIU_001?range=7d
GET /api/sensors/TIU_001?range=30d
```

Supported ranges: `24h`, `7d`, and `30d`.

**Hourly readings**

```text
GET /api/sensors/hourly/TIU_001?hours=168
```

**Electricity forecast**

```text
GET /api/sensors/forecast/TIU_001?hours=168
```

The forecast endpoint uses complete hourly observations from the requested historical period and returns predictions for the next 24 hours.

### ML Service Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check ML service health |
| POST | `/forecast` | Generate the next 24-hour electricity forecast |

Example request structure:

```json
{
  "history": [
    {
      "timestamp": "2026-10-01T00:00:00",
      "consumption_kwh": 35.5
    }
  ]
}
```

The actual forecast request must contain at least 24 consecutive hourly observations.

---

## ♻️ Electricity Emission Factor

CarbonSense uses an electricity emission factor of:

| Parameter | Emission Factor |
|---|---:|
| Electricity | 0.675 kg CO₂/kWh |

Other transportation emission factors are maintained in the backend configuration.

---

## 🚀 Getting Started

To run the complete application locally:

1. Clone the repository:

```bash
git clone https://github.com/vivvene/CarbonSense.git
```

2. Navigate into the project:

```bash
cd CarbonSense
```

3. Install the backend dependencies from the `backend` directory:

```bash
cd backend
npm install
```

4. Configure the required environment variables for the backend, including the MongoDB connection and ML service URL, according to the backend configuration.

5. Start the backend using the start script defined in its `package.json`.

6. Set up and start the ML service by following the Machine Learning Setup instructions above.

7. Open the frontend using the project's configured frontend setup.

**Note:** The backend, database, frontend, and ML service must be configured and running for all integrated features to work.

---

## 🔮 Future Scope

- Integration with physical IoT energy meters and sensors.
- Model training using actual campus electricity-consumption data.
- Improved forecasting through larger historical datasets.
- More detailed campus-wise and building-wise analytics.
- Enhanced sustainability recommendations.
- Expanded carbon tracking across additional activity categories.

---

## 👥 Team CarbonSense

| Team Member | Contribution |
|---|---|
| Shreya Halder | Backend Development & API Integration |
| Suhana Chakrabarti | Frontend Development |
| Ayusi Jaiswal | Carbon Data & Sustainability Research |
| Disha Saha | Recommendations & Quality Assurance |

---

## 🌎 Project Objective

CarbonSense aims to make environmental impact easier to measure, understand, and act upon by combining carbon footprint calculations, consumption monitoring, data analytics, and predictive insights.

### *Measure less. Understand more. Act smarter.* 🌱

---

*Developed as an Environmental Studies (EVS) project at Techno India University.*