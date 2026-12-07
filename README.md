# 💬 Simple Sentiment Analysis Using NLP & Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Domain-NLP-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Interface-Gradio-yellow?style=for-the-badge&logo=gradio&logoColor=black" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Library-Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Library-NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Library-NLTK-4CAF50?style=flat-square" />
  <img src="https://img.shields.io/badge/Library-Matplotlib-11557C?style=flat-square" />
  <img src="https://img.shields.io/badge/Library-Seaborn-4C72B0?style=flat-square" />
  <img src="https://img.shields.io/badge/Model%20Storage-Joblib-blue?style=flat-square" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Technique-Text%20Preprocessing-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Technique-Tokenization-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Technique-Stemming-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/Feature%20Extraction-TF--IDF-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Algorithm-Multinomial%20Naive%20Bayes-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Deployment-Gradio-yellow?style=flat-square" />
</p>

**Key Skills:** Python | Natural Language Processing | Text Cleaning | Tokenization | Stemming | TF-IDF Vectorization | Multinomial Naive Bayes | Text Classification | Model Evaluation | Model Persistence | Gradio

---

## 📌 1. Project Overview

Sentiment Analysis is a Natural Language Processing (NLP) and Machine Learning project that identifies the emotional polarity expressed in textual data.

This project focuses on analyzing customer reviews and classifying them into two sentiment categories:

- **Positive (1)**
- **Negative (0)**

The project uses Natural Language Processing techniques to clean and preprocess text data, convert textual information into numerical features using TF-IDF, and train a Multinomial Naive Bayes classification model.

The trained model can then be used to predict the sentiment of new customer reviews.

### 🎯 Project Objectives

- Understand the fundamentals of Natural Language Processing.
- Analyze and preprocess customer review text.
- Remove unwanted characters and standardize text.
- Perform tokenization and stemming.
- Convert text into numerical representations using TF-IDF.
- Build a sentiment classification model.
- Evaluate model performance using classification metrics.
- Save the trained model and TF-IDF vectorizer.
- Predict sentiment for new customer reviews.
- Explore an interactive Gradio interface for predictions.

## 🧠 2. What is Natural Language Processing (NLP)?

Natural Language Processing is a branch of Artificial Intelligence that enables computers to understand, process, analyze, and generate human language.

Human language is unstructured, meaning that computers cannot directly interpret text in the same way they process numerical data.

NLP techniques transform text into a format that machine learning algorithms can understand.

### Applications of NLP

- Sentiment Analysis
- Chatbots and Virtual Assistants
- Language Translation
- Text Summarization
- Spam Detection
- Named Entity Recognition
- Search Engines
- Customer Feedback Analysis

### What is Sentiment Analysis?

Sentiment Analysis is an NLP task that identifies the emotional polarity of text.

It determines whether a sentence or review expresses a positive, negative, or neutral opinion.

**Example:**

| Customer Review | Sentiment |
|---|---|
| The product is excellent and useful. | Positive |
| I really enjoyed this experience. | Positive |
| The product is very disappointing. | Negative |
| The service was terrible. | Negative |

This project implements binary sentiment classification: Positive and Negative.

## 🎯 3. Business Problem

Businesses receive large amounts of customer feedback through:

- Online shopping platforms
- Product reviews
- Social media
- Customer surveys
- Feedback forms

Manually reading and analyzing every review is time-consuming.

Sentiment Analysis helps automate this process by identifying whether customer feedback expresses a positive or negative opinion.

### Business Benefits

- Understand customer satisfaction.
- Identify negative customer experiences.
- Analyze feedback at scale.
- Support product improvement.
- Monitor customer opinions.
- Improve customer service strategies.

## 📂 4. Dataset Description

**Dataset Name:** `sentiment.csv`

The dataset contains customer reviews and their corresponding sentiment labels.

| Column | Description |
|---|---|
| `review` | Customer review text |
| `sentiment` | Sentiment category (0 or 1) |

### Dataset Summary

| Attribute | Details |
|---|---|
| Dataset Records | 5,000 |
| Records Used for Model Development | 500 |
| Input Feature | Customer Review |
| Target Variable | Sentiment |
| Problem Type | Binary Classification |
| Positive Label | 1 |
| Negative Label | 0 |

### Target Variable

The target variable is `sentiment`.

- `1` represents Positive sentiment.
- `0` represents Negative sentiment.

The model learns patterns from labeled customer reviews and uses those patterns to classify new text.

## 🛠️ 5. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Dataset loading and manipulation |
| NumPy | Numerical operations |
| NLTK | Natural Language Processing and text preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and model evaluation |
| TF-IDF | Text feature extraction |
| Multinomial Naive Bayes | Sentiment classification |
| Joblib | Saving and loading trained objects |
| Gradio | Interactive prediction interface |
| Jupyter Notebook | Development and experimentation |

## 🔬 6. Techniques and Methods Used

| Technique / Method | Explanation |
|---|---|
| Data Loading | Importing customer review data |
| Exploratory Data Analysis | Understanding text and sentiment distribution |
| Data Cleaning | Removing unwanted characters and inconsistencies |
| Lowercasing | Converting text into lowercase |
| Tokenization | Splitting sentences into individual words |
| Stemming | Reducing words to their root forms |
| Text Preprocessing | Preparing textual data for feature extraction |
| TF-IDF Vectorization | Converting text into numerical features |
| Train-Test Split | Separating training and testing data |
| Supervised Learning | Learning from labeled customer reviews |
| Multinomial Naive Bayes | Probabilistic text classification |
| Hyperparameter Tuning | Experimenting with model configuration |
| Model Evaluation | Measuring classification performance |
| Confusion Matrix | Understanding correct and incorrect predictions |
| Model Persistence | Saving the trained model and vectorizer |
| Gradio Interface | Providing an interactive sentiment prediction application |

## ⚙️ 7. Project Workflow

```text
             Business Problem
                    |
                    v
              Dataset Loading
                    |
                    v
             Data Understanding
                    |
                    v
           Exploratory Data Analysis
                    |
                    v
               Data Cleaning
                    |
                    v
            Text Preprocessing
                    |
          ---------------------
          |         |         |
          v         v         v
      Lowercase  Tokenize  Stemming
          |         |         |
          ---------------------
                    |
                    v
             TF-IDF Vectorization
                    |
                    v
              Train-Test Split
                    |
                    v
             Model Building
                    |
                    v
          Multinomial Naive Bayes
                    |
                    v
             Model Evaluation
                    |
                    v
            Hyperparameter Tuning
                    |
                    v
             Best Model Selection
                    |
                    v
              Model Saving
                    |
                    v
           Gradio Interface
                    |
                    v
          New Review Prediction
```

## 🧹 8. Text Preprocessing

Text preprocessing is an important step in NLP because raw text often contains unnecessary characters, inconsistent capitalization, and different word forms.

The objective is to transform text into a cleaner and more consistent representation.

### 8.1 Lowercasing

Converts all text into lowercase so that words with different capitalization are treated consistently.

**Example:**

```text
Input:  THIS PRODUCT IS EXCELLENT
Output: this product is excellent
```

Python:

```python
text = text.lower()
```

### 8.2 Removing Unwanted Characters

Removes punctuation, special characters, and other unwanted symbols from text.

**Example:**

```text
Input:  This product is great!!!
Output: This product is great
```

Python:

```python
import re

text = re.sub(r'[^a-zA-Z\s]', '', text)
```

### 8.3 Tokenization

Tokenization is the process of splitting text into smaller units called tokens.

**Example:**

```text
Input:
"Machine learning is interesting"

Output:
["Machine", "learning", "is", "interesting"]
```

Python:

```python
from nltk.tokenize import word_tokenize

tokens = word_tokenize(text)
```

### 8.4 Stemming

Stemming reduces words to their root or stem form by removing certain word endings.

**Examples:**

| Original Word | Stem |
|---|---|
| Playing | Play |
| Played | Play |
| Studies | Studi |
| Connected | Connect |

Python:

```python
from nltk.stem import PorterStemmer

stemmer = PorterStemmer()

stemmed_words = [
    stemmer.stem(word)
    for word in tokens
]
```

**Why is stemming useful?**

- Reduces different word forms.
- Helps standardize textual information.
- Can reduce vocabulary size.
- Helps the model identify related word patterns.

*Note: Stemming does not always produce grammatically correct dictionary words.*

## 🔢 9. Feature Extraction Using TF-IDF

Machine learning algorithms work with numerical data rather than raw text.

TF-IDF converts text documents into numerical feature vectors by measuring the importance of words within a document relative to the document collection.

**TF-IDF:** Term Frequency – Inverse Document Frequency.

### 9.1 Term Frequency (TF)

Term Frequency measures how frequently a word appears in a document.

\[
TF(t,d)=\frac{\text{Number of occurrences of }t}{\text{Total terms in }d}
\]

Where:

- \(t\) represents a term.
- \(d\) represents a document.

### 9.2 Inverse Document Frequency (IDF)

Inverse Document Frequency measures how informative a word is across the collection of documents.

\[
IDF(t)=\log\left(\frac{N}{DF(t)}\right)
\]

Where:

- \(N\) represents the total number of documents.
- \(DF(t)\) represents the number of documents containing term \(t\).

### 9.3 TF-IDF Formula

\[
TFIDF(t,d)=TF(t,d)\times IDF(t)
\]

Words that appear frequently in a particular document but less frequently across the entire collection can receive higher importance.

### Python Implementation

```python
from sklearn.feature_extraction.text import TfidfVectorizer

tfidf = TfidfVectorizer()

X = tfidf.fit_transform(df["cleaned_review"])
```

**Why TF-IDF?**

- Converts text into numerical features.
- Gives importance to informative words.
- Reduces the influence of very common words.
- Creates sparse feature matrices suitable for machine learning.

## 🤖 10. Machine Learning Algorithm – Multinomial Naive Bayes

Multinomial Naive Bayes is a supervised probabilistic classification algorithm commonly used for text classification.

It is based on Bayes' Theorem and assumes that features are conditionally independent given the class.

### Bayes' Theorem

\[
P(C|X)=\frac{P(X|C)\times P(C)}{P(X)}
\]

Where:

- \(P(C|X)\) is the posterior probability of a class.
- \(P(X|C)\) is the likelihood.
- \(P(C)\) is the prior probability.
- \(P(X)\) is the evidence.

The model estimates the probability that a review belongs to a particular sentiment class.

### How Multinomial Naive Bayes Works

1. Learns word-feature patterns from training reviews.
2. Estimates class probabilities.
3. Calculates the probability of each sentiment for a new review.
4. Compares the class probabilities.
5. Predicts the most likely sentiment.

### Python Implementation

```python
from sklearn.naive_bayes import MultinomialNB

model = MultinomialNB()

model.fit(X_train, y_train)

predictions = model.predict(X_test)
```

### Advantages

- Simple and computationally efficient.
- Works well for many text classification tasks.
- Suitable for sparse feature matrices.
- Supports high-dimensional text features.

### Limitations

- Assumes conditional independence between features.
- Performance depends on the quality of preprocessing and feature extraction.
- May not capture complex word relationships or contextual meaning.

## 📊 11. Model Evaluation

Model evaluation determines how well the trained classifier predicts sentiment.

The project uses the following evaluation methods.

### 11.1 Accuracy Score

Accuracy measures the proportion of correct predictions.

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
\]

### 11.2 Precision

Precision measures how many predicted positive reviews are actually positive.

\[
Precision=\frac{TP}{TP+FP}
\]

### 11.3 Recall

Recall measures how many actual positive reviews are correctly identified.

\[
Recall=\frac{TP}{TP+FN}
\]

### 11.4 F1-Score

F1-score is the harmonic mean of precision and recall.

\[
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
\]

### 11.5 Confusion Matrix

A confusion matrix summarizes correct and incorrect predictions.

| | Predicted Negative | Predicted Positive |
|---|---|---|
| Actual Negative | True Negative | False Positive |
| Actual Positive | False Negative | True Positive |

### Python Implementation

```python
from sklearn.metrics import (
    accuracy_score,
    classification_report,
    confusion_matrix
)

accuracy = accuracy_score(y_test, predictions)

print("Accuracy:", accuracy)

print(classification_report(y_test, predictions))

print(confusion_matrix(y_test, predictions))
```

### Model Performance

The existing README does not yet specify the final test accuracy. Add the actual values from the completed notebook rather than publishing estimated results.

| Evaluation Metric | Result |
|---|---|
| Accuracy | Add actual result |
| Precision | Add actual result |
| Recall | Add actual result |
| F1-Score | Add actual result |

## 💾 12. Model Saving and Loading

After training and selecting the model, it is saved using Joblib.

This allows the model to be reused without repeating the training process.

### Saving the Model

```python
import joblib

joblib.dump(model, "sentiment_model.pkl")
```

### Saving the TF-IDF Vectorizer

```python
joblib.dump(tfidf, "tfidf_vectorizer.pkl")
```

### Loading the Model

```python
loaded_model = joblib.load("sentiment_model.pkl")

loaded_vectorizer = joblib.load("tfidf_vectorizer.pkl")
```

### Why Save Both?

The trained model expects numerical features in the same representation used during training.

Therefore:

- The TF-IDF vectorizer transforms new text into numerical features.
- The saved model predicts the sentiment from those features.

Both objects are necessary for consistent predictions.

## 🧪 13. Predicting Sentiment for New Reviews

Once the model is saved, it can classify new customer reviews.

The prediction workflow is:

1. Accept a new customer review.
2. Apply the same text preprocessing steps.
3. Transform the processed review using the saved TF-IDF vectorizer.
4. Pass the numerical features to the trained model.
5. Generate the sentiment prediction.
6. Display Positive or Negative.

### Example Prediction Code

```python
import joblib

model = joblib.load("sentiment_model.pkl")
vectorizer = joblib.load("tfidf_vectorizer.pkl")

review = ["The product quality is excellent"]

# Apply the same preprocessing function
# used during training before vectorization.
processed_review = preprocess_text(review[0])

review_vector = vectorizer.transform(
    [processed_review]
)

prediction = model.predict(review_vector)

if prediction[0] == 1:
    print("Positive Sentiment")
else:
    print("Negative Sentiment")
```

*The `preprocess_text()` function must use the same cleaning and stemming steps implemented in the training notebook.*

## 🚀 14. Gradio Deployment

Gradio is a Python library used to create interactive web interfaces for machine learning models.

It allows users to interact with a trained model through a simple interface without writing frontend code.

### Application Workflow

1. User enters a customer review.
2. Gradio passes the text to the prediction function.
3. The text is preprocessed.
4. TF-IDF transforms the text into numerical features.
5. The trained Naive Bayes model predicts the sentiment.
6. The application displays the result.

### Example Gradio Interface

```python
import gradio as gr

def predict_sentiment(review):
    processed_review = preprocess_text(review)

    review_vector = vectorizer.transform(
        [processed_review]
    )

    prediction = model.predict(review_vector)[0]

    if prediction == 1:
        return "Positive Sentiment"

    return "Negative Sentiment"


demo = gr.Interface(
    fn=predict_sentiment,
    inputs=gr.Textbox(
        label="Enter Customer Review"
    ),
    outputs=gr.Textbox(
        label="Predicted Sentiment"
    ),
    title="Customer Review Sentiment Analysis"
)

demo.launch()
```

This is an illustrative interface example. Use the actual preprocessing function and loaded model objects from the notebook when running the application.

## 📁 15. Repository Structure

```text
Simple-Sentiment-Analysis-using-NLP/
│
├── Simple Sentiment Analysis using NLP Project/
│   └── Project implementation files
│
├── sentiment.csv
│   └── Customer review dataset
│
├── sentiment_analysis.ipynb
│   └── NLP and machine learning workflow
│
├── sentiment_model.pkl
│   └── Saved trained sentiment classifier
│
├── tfidf_vectorizer.pkl
│   └── Saved TF-IDF vectorizer
│
├── Simple Sentiment Analysis.zip
│   └── Project archive
│
└── README.md
    └── Project documentation
```

*The project archive and repository documentation describe the notebook, dataset, and saved model artifacts. Confirm their exact folder locations when updating this structure.*

## 💻 16. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/Simple-Sentiment-Analysis-using-NLP.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Simple-Sentiment-Analysis-using-NLP
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn joblib gradio jupyter
```

### Step 4: Download NLTK Resources

Depending on the preprocessing functions used in the notebook, install the required NLTK resources.

For example:

```python
import nltk

nltk.download("punkt")
```

If your NLTK version requires the additional tokenizer resource, install `punkt_tab` as well.

### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

Open the sentiment analysis notebook and execute the cells in order.

### Step 6: Test the Model

Enter sample customer reviews and observe the predicted sentiment.

### Step 7: Launch Gradio

Run the Gradio application code after loading the saved model and vectorizer and defining the preprocessing function.

## 🌍 17. Real-World Applications

| Industry | Application |
|---|---|
| E-Commerce | Analyzing product reviews |
| Banking | Understanding customer feedback |
| Healthcare | Analyzing patient feedback |
| Hospitality | Monitoring guest reviews |
| Social Media | Identifying public sentiment |
| Customer Support | Categorizing customer complaints |
| Retail | Measuring customer satisfaction |

These are potential applications of sentiment classification, not additional implemented features.

## ⚠️ 18. Project Limitations

- The model classifies only Positive and Negative sentiment.
- Neutral sentiment is not included.
- Only a 500-record sample of the 5,000-record dataset was used for model development.
- Traditional TF-IDF features do not fully capture contextual meaning.
- Sarcasm, slang, spelling variations, and complex expressions may affect predictions.
- Model performance depends on data quality and the representativeness of the training sample.
- Predictions should be evaluated on unseen data before real-world use.

## 🔮 19. Future Enhancements

- Train and evaluate the model using the complete dataset.
- Experiment with Logistic Regression and Support Vector Machines.
- Compare different text vectorization methods.
- Improve text preprocessing.
- Include neutral sentiment classification.
- Experiment with Word2Vec and other word embeddings.
- Explore advanced Transformer models such as BERT.
- Improve the Gradio interface.
- Evaluate model performance on more diverse customer reviews.

## 📖 20. Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Natural Language Processing concepts.
- Working with customer review datasets.
- Performing text cleaning and preprocessing.
- Implementing tokenization and stemming.
- Converting textual data into numerical features using TF-IDF.
- Understanding probabilistic classification.
- Implementing Multinomial Naive Bayes.
- Evaluating classification models.
- Saving and loading models using Joblib.
- Predicting sentiment for new customer reviews.
- Creating interactive applications using Gradio.

## 📝 21. Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be combined to automate customer review sentiment classification.

Text preprocessing techniques such as lowercasing, character cleaning, tokenization, and stemming prepare the review data for analysis.

TF-IDF converts the processed text into numerical features, and the Multinomial Naive Bayes algorithm uses these features to classify reviews into Positive and Negative categories.

The project also demonstrates model evaluation, model persistence, and interactive prediction using Gradio.

It provided practical experience in NLP, text classification, feature extraction, and machine learning application development.

---

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

**Areas of Interest:**
- Python Programming
- Natural Language Processing
- Machine Learning
- Data Science
- Artificial Intelligence

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
