# TRONIXIA_ML_07
# Sentiment Analysis using NLP and Machine Learning

## Overview
This project focuses on sentiment analysis of customer reviews using Natural Language Processing (NLP) techniques. The objective is to classify reviews as positive or negative based on their textual content.

The project demonstrates how machine learning can be applied to analyze customer feedback and extract meaningful insights.

---

## Dataset
- Dataset: Amazon Customer Reviews Dataset
- Features used:
  - Text → Review content
  - Score → Rating (1 to 5)

### Label Creation:
- Score ≥ 4 → Positive (1)
- Score ≤ 2 → Negative (0)
- Score = 3 → Removed (Neutral reviews)

Due to file size limitations, the dataset is not included in this repository.

You can download it from:
https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

---

## Methodology

### 1. Data Preprocessing
- Selected relevant columns (Text, Score)
- Removed missing values
- Converted ratings into binary sentiment labels
- Removed neutral reviews for clear classification

### 2. Text Processing
- Applied TF-IDF vectorization
- Removed stop words
- Limited features to top 5000 important words

### 3. Model Training
- Logistic Regression model used
- Suitable for high-dimensional sparse text data

### 4. Evaluation Metrics
- Accuracy
- Precision
- Recall
- Classification Report

---

## Results

- The model achieved strong performance in classifying positive and negative sentiments
- TF-IDF effectively captured important textual features
- Logistic Regression provided a reliable baseline for text classification

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Jupyter Notebook
- GitHub

---

## Key Learning Outcomes

- Converting text data into numerical features
- Handling real-world unstructured data
- Applying TF-IDF for feature extraction
- Building NLP classification models
- Evaluating model performance using multiple metrics

---

## Conclusion

This project demonstrates the application of NLP and machine learning techniques for sentiment analysis. By transforming text into structured features and applying classification algorithms, it is possible to derive valuable insights from customer reviews and support data-driven decisions.
