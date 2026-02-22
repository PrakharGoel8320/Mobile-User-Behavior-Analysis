#  Mobile Device Usage and User Behavior Analysis

##  Author
**Prakhar Goel**

---

##  Project Objective

The objective of this project is to perform **Exploratory Data Analysis (EDA)** and build machine learning models to predict **User Behavior Class** based on mobile device usage patterns.

This project demonstrates how data preprocessing, visualization, and machine learning techniques can be used to analyze real-world behavioral data.

---

##  Dataset Information

Dataset Source:
https://www.kaggle.com/datasets/valakhorasani/mobile-device-usage-and-user-behavior-dataset

The dataset contains **700 user records** with features describing mobile usage habits.

### Features Included
- User ID
- Device Model
- Operating System
- App Usage Time (min/day)
- Screen On Time (hours/day)
- Battery Drain (mAh/day)
- Number of Apps Installed
- Data Usage (MB/day)
- Age
- Gender
- **User Behavior Class (Target Variable)**

---

##  Tools & Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

---

##  Project Workflow

###  Data Loading
- Dataset imported using Pandas
- Initial inspection using `.head()`, `.info()`, and `.describe()`

###  Data Cleaning
- Checked for missing values
- No null values found

###  Data Preprocessing
- Categorical variables encoded using **LabelEncoder**
- Features scaled using **StandardScaler**

###  Exploratory Data Analysis (EDA)
Performed multiple visualizations to understand data patterns:

- Correlation Heatmap
- Screen Time vs Battery Drain
- Age Distribution Analysis
- Usage behavior trends

### Key Insights
- Higher screen-on time results in higher battery consumption.
- App usage time strongly relates to user behavior class.
- Device usage patterns vary across age groups.

---

##  Machine Learning Models Implemented

The following classification models were trained:

- Logistic Regression
- Decision Tree Classifier
- K-Nearest Neighbors (KNN)

---

##  Model Training Process

1. Features separated into **X** and **y**
2. Data scaled using StandardScaler
3. Dataset split into:
   - 80% Training Data
   - 20% Testing Data
4. Models trained on training dataset
5. Predictions evaluated on test dataset

---

##  Model Evaluation Metrics

Models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

The comparison helps identify the best-performing algorithm for behavior prediction.

---

##  Results

Machine learning models successfully learned patterns from mobile usage data and predicted user behavior classes with good accuracy.

Decision Tree and KNN showed competitive performance compared to Logistic Regression.

---

##  How to Run the Project

### Option 1 — Google Colab
Open the notebook using the provided Colab link and run all cells sequentially.

Link: [https://colab.research.google.com/drive/1ejvPUi9N08makCi-NwKokDJj6MyDtUXx?usp=sharing]

### Option 2 — Local Environment

Clone the repository:

```bash
git clone https://github.com/PrakharGoel8320/Mobile-User-Behavior-Analysis
