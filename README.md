# Sentiment Analysis Using NLP and Machine Learning

## Project Overview
This project focuses on building a Sentiment Analysis model using Natural Language Processing (NLP) and Machine Learning.

The model analyzes customer reviews and classifies them into two categories:
- **Positive (1)**
- **Negative (0)**

The main objective is to understand text data, preprocess customer reviews, extract useful features, and build a machine learning model that can predict the sentiment of a given review.

## Business Problem
Businesses receive large amounts of customer feedback through reviews and online platforms. Manually analyzing every review is time-consuming.

This project helps automate the process by identifying whether a customer review expresses a positive or negative sentiment.

## Dataset
- **Dataset name:** sentiment.csv
- **Number of records:** 5,000
- **Columns:**
  - `review` – Customer review text
  - `sentiment` – Sentiment label (0 or 1)

A sample of 500 records was used for model development.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- TF-IDF
- Multinomial Naive Bayes
- Joblib
- Gradio

## Project Workflow

1. Business Problem Understanding
2. Dataset Loading
3. Data Understanding and EDA
4. Data Cleaning
5. Text Preprocessing
   - Lowercasing
   - Removing unwanted characters
   - Tokenization
   - Stemming using Porter Stemmer
6. Feature Extraction using TF-IDF
7. Train-Test Split
8. Model Building using Multinomial Naive Bayes
9. Model Evaluation
10. Hyperparameter Tuning
11. Saving the Best Model
12. Gradio Deployment
13. Testing with New Reviews

## Machine Learning Algorithm
**Multinomial Naive Bayes**

TF-IDF (Term Frequency-Inverse Document Frequency) is used to convert text reviews into numerical features that the machine learning model can understand.

## Model Evaluation
The model is evaluated using:
- Accuracy Score
- Classification Report
- Confusion Matrix

**Model accuracy:** Add your actual test accuracy here after running the notebook.

## Deployment
The trained model is saved using Joblib and can be integrated with a Gradio interface to accept new customer reviews and predict their sentiment.

## Project Structure

```text
Sentiment-Analysis-NLP/
│
├── sentiment.csv
├── sentiment_analysis.ipynb
├── sentiment_model.pkl
├── tfidf_vectorizer.pkl
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn joblib gradio
```

3. Open the Jupyter Notebook.
4. Run the cells step by step.
5. Test the model using sample customer reviews.
6. Launch the Gradio interface if deployment is included.

## Future Improvements
- Train the model using the complete dataset.
- Experiment with other classification algorithms.
- Improve text preprocessing.
- Tune model hyperparameters.
- Explore advanced NLP techniques such as Word Embeddings and Transformers.

## Conclusion
This project demonstrates how Natural Language Processing and Machine Learning can be used to classify customer reviews into positive and negative sentiments. It provides practical experience with text preprocessing, feature extraction, model training, evaluation, and deployment.

**Project developed as part of my Data Science and Machine Learning learning journey.**
