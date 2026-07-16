# 🩺 Diabetes Prediction Web Application

> A Machine Learning-powered web application that predicts the likelihood of diabetes based on patient health parameters using a Support Vector Machine (SVM) model.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-black.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)
![Accuracy](https://img.shields.io/badge/Accuracy-70.77%25-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

---

# 📖 Overview

Diabetes is one of the most common chronic diseases worldwide. Early detection can significantly improve treatment outcomes and quality of life.

This project is a **Machine Learning-based Diabetes Prediction System** that enables users to enter basic medical information and receive an instant prediction indicating whether they are likely to have diabetes.

The application is built using **Flask** for the backend, **HTML/CSS** for the frontend, and **Scikit-learn** for training the machine learning model. The Support Vector Machine (SVM) classifier achieved an **accuracy of 70.77% (0.7077)** on the test dataset.

---

# ✨ Features

- 🔍 Predicts diabetes risk using Machine Learning
- 🤖 Trained using a Support Vector Machine (SVM)
- 📊 Feature scaling using MinMaxScaler
- 🌐 Interactive web application built with Flask
- ⚡ Real-time diabetes prediction
- 🎨 Clean and responsive user interface
- 💾 Pre-trained model for fast inference
- 📈 Achieved **70.77% prediction accuracy**

---

# 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Backend | Flask |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Frontend | HTML5, CSS3 |
| Dataset | Pima Indians Diabetes Dataset |

---

# 📂 Project Structure

```text
Diabetes-Prediction/
│
├── app.py                  # Flask application
├── model.py                # Machine Learning model training
├── diabetes.ipynb          # Jupyter Notebook
├── diabetes.csv            # Dataset
├── model.pkl               # Trained SVM model
├── scaler.pkl              # Saved MinMaxScaler
│
├── templates/
│   └── index.html
│
├── static/
│   └── css/
│       └── style.css
│
├── requirements.txt
└── README.md
```

---

# 📊 Dataset

The project uses the **Pima Indians Diabetes Dataset**, a widely used dataset for binary classification tasks in healthcare.

### Features Used

- Glucose Level
- Skin Thickness
- Insulin Level
- Age

### Target Variable

| Value | Meaning |
|-------|---------|
| 0 | Non-Diabetic |
| 1 | Diabetic |

---

# 🧠 Machine Learning Pipeline

```text
Dataset
      │
      ▼
Data Preprocessing
      │
      ▼
Feature Selection
      │
      ▼
MinMax Feature Scaling
      │
      ▼
Train-Test Split
      │
      ▼
Support Vector Machine (SVM)
      │
      ▼
Model Evaluation
      │
      ▼
Save Model (.pkl)
      │
      ▼
Flask Deployment
```

---

# 🚀 Installation

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Diabetes-Prediction.git
```

```bash
cd Diabetes-Prediction
```

---

## 2️⃣ Create a Virtual Environment (Recommended)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Run the Application

```bash
python app.py
```

---

## 5️⃣ Open Your Browser

Visit:

```text
http://127.0.0.1:5000/
```

---

# 💻 Application Workflow

1. Enter the patient's health information.
2. Click the **Predict Now** button.
3. Input data is scaled using the saved **MinMaxScaler**.
4. The trained **Support Vector Machine (SVM)** model predicts the result.
5. The prediction is displayed instantly on the webpage.

---

# 📈 Model Performance

The model was trained using the **Pima Indians Diabetes Dataset** with an **80:20 train-test split**.

| Parameter | Value |
|-----------|--------|
| Algorithm | Support Vector Machine (SVM) |
| Kernel | Linear |
| Feature Scaling | MinMaxScaler |
| Train-Test Split | 80% Training / 20% Testing |
| Random State | 42 |
| **Model Accuracy** | **70.77% (0.7077)** |

### 📊 Performance Summary

The trained **Support Vector Machine (SVM)** model achieved an **accuracy of 70.77%** on the test dataset. This means the model correctly classified approximately **71 out of every 100 patient records**, making it a reliable baseline model for diabetes prediction.

---

# 📷 Screenshots

## Home Page

> Add your application's home page screenshot here.

```text
screenshots/home.png
```

## Prediction Result

> Add your prediction result screenshot here.

```text
screenshots/result.png
```

---

# 📦 Requirements

Create a `requirements.txt` file containing:

```text
Flask
numpy
pandas
scikit-learn
joblib
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# 🔮 Future Enhancements

- Improve prediction accuracy through hyperparameter tuning.
- Compare multiple machine learning algorithms.
- Deploy the application on Render, Railway, or AWS.
- Store prediction history using a database.
- Add user authentication.
- Display prediction confidence score.
- Enhance the user interface using Bootstrap or React.

---

# 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

# 📜 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and research purposes.

---

# 👨‍💻 Author

**Your Name**

Aspiring Data Scientist | Machine Learning Enthusiast

- 💼 LinkedIn: www.linkedin.com/in/amit-kumar-singh2006
- 🐙 GitHub: [https://github.com/your-username](https://github.com/AmitKumar0906)
- 📧 Email: your-email@example.com

---

## ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub. It helps others discover the project and supports future development.

---

**Made with ❤️ using Python, Flask, and Machine Learning**
