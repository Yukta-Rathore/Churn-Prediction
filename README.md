#  Customer Churn Prediction

> A machine learning web application that predicts whether a telecom customer is likely to churn, built with **Flask** + **Scikit-learn** and a modern dark UI.

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.0+-000000?style=for-the-badge&logo=flask&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5&logoColor=white)

---

## 🖼️ Preview

### Input Form
![Churn Prediction - Input Form](https://github.com/Yukta-Rathore/Churn-Prediction/blob/main/images/Screenshot1.png?raw=true)

### Prediction Output
![Churn Prediction - Output Section](https://github.com/Yukta-Rathore/Churn-Prediction/blob/main/images/Screenshot2.png?raw=true)

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Input Features](#-input-features)
- [How It Works](#-how-it-works)

---

## 🔍 About the Project

Customer churn is one of the most critical problems in the telecom industry. Losing a customer is far more expensive than retaining one. This project uses **machine learning** to predict whether a customer will churn based on their account details, services subscribed, and billing information.

The model is served through a **Flask web application** with a clean, terminal-themed interface where users can enter customer data and get an instant churn prediction.

---

## ✨ Features

- 🔮 **Real-time Churn Prediction** — Enter customer data and get an instant result
- 🧠 **ML-Powered** — Trained Scikit-learn model under the hood
- 🌐 **Web Interface** — Clean dark-themed UI built with HTML + Bootstrap
- ⚡ **Flask Backend** — Lightweight Python server handling predictions
- 📊 **19 Input Features** — Covers all key customer attributes

---

## 🛠️ Tech Stack

|     Layer    |           Technology         |
|--------------|------------------------------|
| **Frontend** | HTML5, CSS3, Bootstrap 4.3   |
| **Backend**  | Python, Flask                |
| **ML Model** | Scikit-learn                 |
| **Data**     | Pandas, NumPy                |
| **Fonts**    | Google Fonts (Syne, DM Mono) |

---

## 📁 Project Structure

```
churn-prediction/
│
├── app.py                  # Flask application & prediction logic
├── model.sav               # Trained ML model (Scikit-learn)
├── requirements.txt        # Python dependencies
│
├── templates/
│   └── home.html          # Main UI (dark terminal theme)
│
└── README.md               # You are here
```

---

## 📥 Input Features

The model takes the following 19 features as input:

|  #  |      Feature      |                      Description                    |
|-----|-------------------|-----------------------------------------------------|
|  1  | `SeniorCitizen`   | Whether the customer is a senior citizen (0 or 1)   |
|  2  | `MonthlyCharges`  | Monthly charges in USD                              |
|  3  | `TotalCharges`    | Total charges over the contract                     |
|  4  | `gender`          | Male or Female                                      |
|  5  | `Partner`         | Whether the customer has a partner (Yes/No)         |
|  6  | `Dependents`      | Whether the customer has dependents (Yes/No)        |
|  7  | `PhoneService`    | Whether they have phone service (Yes/No)            |
|  8  | `MultipleLines`   | Multiple phone lines (Yes/No/No phone service)      |
|  9  | `InternetService` | Type of internet service (DSL/Fiber optic/No)       |
|  10 | `OnlineSecurity`  | Online security add-on (Yes/No)                     |
|  11 | `OnlineBackup`    | Online backup add-on (Yes/No)                       |
|  12 | `DeviceProtection`| Device protection add-on (Yes/No)                   |
|  13 | `TechSupport`     | Tech support add-on (Yes/No)                        |
|  14 | `StreamingTV`     | TV streaming service (Yes/No)                       |
|  15 | `StreamingMovies` | Movie streaming service (Yes/No)                    |
|  16 | `Contract`        | Contract type (Month-to-month/One year/Two year)    |
|  17 | `PaperlessBilling`| Paperless billing (Yes/No)                          |
|  18 | `PaymentMethod`   | Payment method (Electronic check/Mailed check/etc.) |
|  19 | `tenure`          | Number of months with the company                   |

---

## ⚙️ How It Works

```
User Input (HTML Form)
		↓
Flask receives POST request at /
		↓
Data is preprocessed & passed to ML model
		↓
Model returns prediction + confidence
		↓
Result displayed back on the page
```

The ML model was trained on the **Telco Customer Churn dataset** using Scikit-learn. The trained model is saved as `model.sav` and loaded at runtime by Flask for fast inference.

---

<p align="center">Built with 🖤 using Flask & Scikit-learn</p>
