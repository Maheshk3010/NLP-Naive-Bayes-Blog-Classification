# 📰 NLP – Blog Classification using Naive Bayes

## 📌 Project Overview
This project implements a Natural Language Processing (NLP) pipeline to classify blog posts into predefined categories using the Naive Bayes algorithm.

Additionally, sentiment analysis is performed to understand the emotional tone of blog content.

---

## 📂 Dataset Information
- Dataset File: blogs.csv
- Text Column: Data
- Target Column: Labels
- Each row represents a blog post with its corresponding category.

---

## 🧠 Methodology

### 1️⃣ Data Exploration
- Loaded dataset
- Checked structure and missing values
- Reviewed class distribution

### 2️⃣ Text Preprocessing
- Converted text to lowercase
- Removed punctuation and special characters
- Removed stopwords using NLTK
- Cleaned and tokenized text

### 3️⃣ Feature Engineering
- Applied TF-IDF Vectorization
- Converted text into numerical representation suitable for model training

### 4️⃣ Model Building – Naive Bayes
- Split dataset into training and testing sets
- Trained Multinomial Naive Bayes classifier
- Generated predictions on test data

### 5️⃣ Model Evaluation
- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report

### 6️⃣ Sentiment Analysis
- Used TextBlob for polarity detection
- Categorized blog posts into:
  - Positive
  - Negative
  - Neutral
- Analyzed sentiment distribution across categories

---

## 🛠 Technologies Used
- Python
- Pandas
- NLTK
- Scikit-learn
- TextBlob
- Matplotlib (for visualization)

---

## 👨‍💻 Author
Mahesh Kale  
B.Sc CS (AIML & VR)  
Data Science Intern | Machine Learning Enthusiast
