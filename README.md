# Academic Success & Student Dropout Prediction

## Project Overview

This project focuses on predicting the academic outcomes of higher education students using Machine Learning techniques. The main objective is to identify whether a student is likely to **Dropout, remain Enrolled, or Graduate** based on different academic, demographic, and socioeconomic factors.

The project uses a dataset containing information about 4,424 students. Through data analysis, visualization, preprocessing, and classification algorithms, we explored the relationship between student characteristics and their academic outcomes.

This project was developed as part of the **CSE437 course at BRAC University**.

## Objectives

- Analyze student data to understand the factors influencing academic success.
- Identify relationships between demographic, academic, and socioeconomic features.
- Build machine learning models to predict student academic outcomes.
- Compare different classification algorithms based on their performance.
- Explore how machine learning can help educational institutions identify students who may be at risk of dropping out.

## Dataset

The project uses an Academic Success Prediction dataset containing 4,424 student records.

The dataset includes features related to:

- Demographic information
- Previous academic qualifications
- Enrollment information
- Financial status
- Scholarship and tuition fee information
- Socioeconomic indicators
- Macroeconomic factors

**Target Variable:**

The target variable consists of three categories:

| Class | Outcome |
|---|---|
| 0 | Dropout |
| 1 | Enrolled |
| 2 | Graduate |

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the dataset using Pandas.
- Examined dataset dimensions, feature names, and data types.
- Identified numerical and categorical variables.

### 2. Data Preprocessing
- Removed unnecessary columns.
- Checked for missing values.
- Handled missing numerical values using mean imputation.
- Converted target labels into numerical representations.
- Applied StandardScaler for feature scaling.

### 3. Exploratory Data Analysis (EDA)
- Generated descriptive statistics.
- Analyzed feature variance and skewness.
- Created boxplots and density plots.
- Visualized categorical feature distributions.
- Performed correlation analysis using a heatmap.
- Examined the distribution of the three target classes.

### 4. Model Training

Three supervised machine learning algorithms were implemented and compared:

- **K-Nearest Neighbors (KNN):** Classifies students based on similarities with nearby data points.
- **Gaussian Naive Bayes:** Uses probability-based classification to predict student outcomes.
- **Support Vector Machine (SVM):** Uses an RBF kernel to classify students into different outcome categories.

### 5. Model Evaluation

The dataset was divided into training and testing sets using a 70:30 split.

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Results

The following table summarizes the performance of the three classification models:

| Model | Accuracy | Weighted F1-score |
|---|---:|---:|
| K-Nearest Neighbors | 55% | 54% |
| Gaussian Naive Bayes | 56% | 52% |
| SVM (RBF Kernel) | **62%** | **56%** |

### Key Findings

- SVM achieved the highest overall accuracy of 62%.
- Gaussian Naive Bayes achieved the highest recall for Graduate students at 78%.
- KNN showed relatively balanced performance across Dropout and Graduate categories.
- All three models struggled to correctly identify students in the Enrolled category.
- Scholarship status showed a positive correlation with academic success.
- Debtor status and age at enrollment showed negative correlations with academic outcomes.

### Challenges

One of the major challenges identified during this project was class imbalance. The Enrolled category represented a smaller portion of the dataset, making it difficult for the models to identify these students accurately.

Further improvements could include:
- Applying SMOTE to address class imbalance.
- Using class weights during model training.
- Experimenting with additional machine learning algorithms.
- Improving feature selection and feature engineering.
- Adjusting classification thresholds to improve minority-class recall.

## Team Members

| Name | Student ID |
|---|---|
| Ashiqul Alam | 21301336 |
| MD Arif Jawad Alvi | 21301039 |
| MD Ashraful Alam | 24241243 |

**Department of Computer Science and Engineering**  
BRAC University

## Conclusion

Through this project, we explored how machine learning can be used to analyze student academic performance and predict potential dropout risks.

Although the models achieved moderate accuracy, the results highlighted the importance of socioeconomic and academic factors in predicting student outcomes. The project also provided practical experience in data preprocessing, exploratory data analysis, machine learning implementation, and model evaluation.

The findings suggest that further improvements in handling class imbalance and feature engineering could make these prediction models more useful for identifying students who may need additional academic support.
