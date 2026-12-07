# 🍷 Wine Classification Using Machine Learning

A Machine Learning-based web application that classifies wine samples based on their chemical properties using a **Random Forest Classifier**. The application is built with Python and Streamlit, providing an interactive interface for predicting wine quality classes.

---

## 📌 Project Overview

Wine Classification Using Machine Learning is a predictive analytics project designed to classify wine samples using their chemical characteristics. The project utilizes a trained Random Forest Classifier and StandardScaler to preprocess data and generate accurate classification results.

Users can enter wine feature values through a Streamlit web application and instantly receive the predicted wine class.

---

## ✨ Features

- Classify wine samples using Machine Learning.
- User-friendly Streamlit interface.
- Real-time prediction results.
- Feature scaling using StandardScaler.
- Random Forest-based classification model.
- Interactive and responsive design.
- Easy-to-use input form for wine analysis.

---

## 🛠️ Technologies Used

- Python
- Machine Learning
- Random Forest Classifier
- Scikit-learn
- NumPy
- Pandas
- Streamlit
- Pickle

---

## 📁 Project Files

| File Name | Description |
|------------|-------------|
| `app.py` | Streamlit application for wine classification |
| `New_RFmodel.pkl` | Trained Random Forest model |
| `New_scaler.pkl` | StandardScaler used for feature scaling |
| `requirements.txt` | Required Python libraries |
| `README.md` | Project documentation |

---

## 📊 Input Features

The model uses the following chemical properties of wine:

1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol

---

## 🤖 Machine Learning Algorithm

### Random Forest Classifier

The Random Forest Classifier is used to classify wine samples based on their chemical properties.

### Data Preprocessing

- StandardScaler is used for feature scaling.
- Input values are transformed before being passed to the trained model.
- The scaled features are used for prediction.

---

## ⚙️ How to Run Locally

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd YOUR_PROJECT_FOLDER
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Streamlit Application

```bash
streamlit run app.py
```

---

## 🎯 Project Objective

The primary objective of this project is to develop a Machine Learning model that accurately classifies wine samples based on their chemical characteristics. The project demonstrates the application of data preprocessing, feature scaling, and machine learning algorithms in solving real-world classification problems.

---

## 🚀 Future Enhancements

- Improve model accuracy using advanced ensemble methods.
- Add graphical data visualizations.
- Support multiple wine datasets.
- Deploy the application on cloud platforms.
- Include detailed prediction analysis and reports.

---

## ✅ Conclusion

The Wine Classification Using Machine Learning project demonstrates the practical application of Machine Learning techniques in classification tasks. By utilizing a Random Forest Classifier and StandardScaler, the system can accurately classify wine samples based on their chemical properties. The Streamlit web application provides an interactive and user-friendly platform for making predictions, showcasing the effectiveness of Machine Learning in data-driven decision-making.

---

## 👩‍💻 Author

**VSM**

---

## 📄 Disclaimer

This project is developed for educational and learning purposes only. The prediction results are intended for analytical and demonstration purposes and should not be considered a substitute for professional laboratory testing or expert evaluation.
