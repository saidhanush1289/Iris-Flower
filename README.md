# 🌸 Iris Flower Classification Web App

A machine learning web application built with **Python**, **Flask**, and **Scikit-learn** that classifies Iris flowers into three species (**Setosa**, **Versicolor**, and **Virginica**) using a K-Nearest Neighbors (KNN) model.

## 🚀 Features
- **Interactive Web Interface:** Clean HTML frontend to input flower measurements.
- **Real-Time Predictions:** Uses a pre-trained KNN model (`KNN_model.pkl`) to instantly predict the Iris species.
- **Deployment Ready:** Configured with a `Procfile` and `requirements.txt` for easy cloud deployment (e.g., Render, Heroku).

## 🛠️ Tech Stack
- **Backend:** Python, Flask
- **Machine Learning:** Scikit-learn (K-Nearest Neighbors), NumPy / Pandas
- **Frontend:** HTML, CSS (`templates/`)
- **Deployment:** Gunicorn (`Procfile`)

## 📂 Project Structure
```text
Iris-Flower/
├── templates/          # HTML templates for the web interface
├── KNN_model.pkl       # Trained K-Nearest Neighbors classification model
├── app.py              # Flask application and prediction routes
├── requirements.txt    # Python dependencies
├── Procfile            # Deployment process configuration
└── README.md           # Project documentation
