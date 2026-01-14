IMDB Movie Review Sentiment Analysis using Text Preprocessing

This project implements sentiment analysis on the IMDB Movie Review dataset using Natural Language Processing techniques and Machine Learning. The objective is to classify movie reviews into positive or negative categories based on their textual content

Project Overview

Text data plays an important role in modern applications such as recommendation systems and opinion mining. This project demonstrates a complete text preprocessing workflow followed by feature extraction using TF-IDF and classification using Logistic Regression.



Dataset Description

Dataset Name: IMDB Movie Review Dataset  
Total Samples: 50,000 movie reviews  
Classes:
- Positive reviews (label 1)
- Negative reviews (label 0)

The dataset contains balanced classes and is widely used for sentiment analysis tasks.



Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn


Text Preprocessing Methodology

The following preprocessing steps are applied to clean and normalize the text data:

1. Conversion of text to lowercase
2. Removal of HTML tags
3. Removal of punctuation and non-alphabetic characters
4. Tokenization of text into words
5. Removal of stopwords
6. Lemmatization to reduce words to their base form
7. Feature extraction using TF-IDF vectorization


Machine Learning Model

Algorithm Used: Logistic Regression  
Feature Extraction Method: TF-IDF  
Maximum Features: 5000  
Training and Testing Split: 80 percent training, 20 percent testing



Model Evaluation

The performance of the trained model is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix visualization



How to Run the Project

1. Open Google Colab
2. Uploaded the notebook file named IMDB_Text_Preprocessing.ipynb
3. Upload the dataset file named IMDB Dataset.csv
4. Run all notebook cells in sequence


Project Output

- Cleaned and preprocessed movie reviews
- Tr
