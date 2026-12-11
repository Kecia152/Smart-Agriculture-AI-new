# Smart Agriculture AI

Smart Agriculture AI is a web-based agricultural decision support platform that combines machine learning, deep learning, weather data, market forecasting, and generative AI to provide practical insights for agricultural planning.

The application brings multiple agriculture-focused tools together in a single Flask-based platform, including crop recommendation, smart irrigation, plant disease detection, crop yield prediction, market forecasting, subsidy information, and an AI-powered agricultural assistant.

## Live Link

[Smart Agriculture AI](https://smart-agriculture-ai-bq4h.onrender.com)

## Overview

Agricultural decision-making often requires considering multiple factors such as soil conditions, weather, crop suitability, irrigation requirements, disease symptoms, expected yield, and market conditions.

This project integrates these requirements into one platform where users can access different prediction and information modules through a unified web interface.

## Key Features

### 1. Crop Recommendation

Recommends suitable crops based on agricultural and environmental parameters such as:

- Nitrogen
- Phosphorus
- Potassium
- Temperature
- Humidity
- Soil pH
- Rainfall

A trained machine learning model processes the input parameters and provides a crop recommendation.

### 2. Smart Irrigation

Provides irrigation recommendations based on relevant agricultural and environmental conditions using a trained machine learning model.

### 3. Plant Disease Detection

Allows users to upload plant images and uses a deep learning image-classification model to identify supported plant diseases.

The module uses an EfficientNet-based model for image classification.

### 4. Crop Yield Prediction

Estimates expected agricultural yield based on historical agricultural data and selected crop and environmental parameters.

The application uses trained machine learning models and preprocessing components to generate yield predictions.

### 5. Market Forecasting

Provides historical and forecast-based insights for agricultural commodities using time-series data and forecasting models.

### 6. Weather Information

Integrates weather information into the application to provide current weather conditions and forecast information that can support agricultural planning.

### 7. Government Subsidies

Provides information about agricultural subsidy schemes and related resources through a dedicated subsidy module.

### 8. AI Agricultural Assistant

Provides an AI-powered conversational interface for agriculture-related questions using generative AI.

The assistant is integrated with the application through the Groq API.

### 9. User and Admin Management

The platform includes:

- User registration and login
- User sessions
- Prediction history
- Admin authentication
- Admin dashboard
- User and system management

## Machine Learning and AI

The project uses multiple models depending on the agricultural task.

| Module | Approach |
|---|---|
| Crop Recommendation | Scikit-learn classification model |
| Smart Irrigation | Scikit-learn classification model |
| Crop Yield Prediction | Machine learning regression |
| Plant Disease Detection | EfficientNet-based deep learning model |
| Market Forecasting | LSTM / time-series forecasting |
| AI Assistant | Generative AI |

Models are loaded on demand where appropriate to reduce application startup memory usage during deployment.

## Technology Stack

### Backend
- Python
- Flask
- Gunicorn

### Frontend
- HTML
- CSS
- JavaScript

### Machine Learning and Data
- Scikit-learn
- TensorFlow
- Keras
- Pandas
- NumPy
- SciPy
- Joblib

### Database
- SQLite

### APIs and Services
- Groq API
- Weather API
- Render

## System Architecture

```text
                         Smart Agriculture AI
                                  |
                    +-------------+-------------+
                    |                           |
                Flask Backend              Web Interface
                    |                           |
        +-----------+-----------+               |
        |           |           |               |
   ML Models    Deep Learning  APIs             |
        |           |           |               |
        |           |      Weather / Groq       |
        |           |                           |
        +-----------+---------------------------+
                    |
                 SQLite
                    |
          User & Prediction History
