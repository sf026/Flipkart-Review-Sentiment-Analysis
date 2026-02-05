# Flipkart Review Sentiment Analysis

##  Project Overview
This project performs **sentiment analysis on real-time Flipkart product reviews** using Natural Language Processing (NLP) and Machine Learning techniques. The objective is to classify customer reviews as **positive or negative** and identify key pain points expressed in negative reviews.

The trained sentiment classification model is deployed as a **Flask web application** and hosted on an **AWS EC2 instance** for real-time inference.

---

##  Objectives
- Classify Flipkart product reviews into positive or negative sentiment
- Analyze customer dissatisfaction through negative reviews
- Build and evaluate a machine learning-based sentiment classifier
- Deploy the trained model using Flask
- Host the application on AWS EC2

---

##  Dataset Description
- **Source**: Flipkart (pre-scraped dataset provided for the assignment)
- **Product**: YONEX MAVIS 350 Nylon Shuttle
- **Total Reviews**: 8,518
- **Dataset Used**: `reviews_badminton`

### Dataset Features
- Reviewer Name  
- Review Title  
- Review Text  
- Ratings (1–5)  
- Place of Review  
- Up Votes / Down Votes  
- Month  

 *As per project rules, no additional scraping was performed for sentiment analysis.*

---

##  Sentiment Labeling Strategy
Since explicit sentiment labels were not available, labels were derived from ratings:

| Rating | Sentiment |
|------|----------|
| 4–5 | Positive |
| 1–2 | Negative |
| 3 | Removed (Neutral) |

---

##  Data Preprocessing
- Lowercasing
- Removal of special characters and punctuation
- Stopword removal
- Lemmatization
- Combination of review title and review text

---

##  Feature Extraction
- **TF-IDF Vectorization**
  - Unigrams and bigrams
  - Maximum 5,000 features

---

##  Model Training
- **Algorithm**: Logistic Regression
- **Train-Test Split**: 80% / 20%
- **Evaluation Metric**: F1-Score

The model achieved a strong F1-score, indicating effective sentiment classification performance.

---

##  Pain Point Analysis
Negative reviews were analyzed separately to identify frequent issues such as:
- Poor product quality
- Durability problems
- Damaged or broken shuttlecocks
- Overpricing
- Packaging issues

These insights help understand customer dissatisfaction.

---

##  Web Application
A Flask-based web application was developed to:
- Accept user review input
- Perform text preprocessing
- Predict sentiment in real time

### Tech Stack
- Python
- Flask
- Scikit-learn
- NLTK
- HTML & CSS

