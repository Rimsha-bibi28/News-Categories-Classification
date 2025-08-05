News Category Classification

[1]Overview

This project builds a machine learning pipeline to classify news articles into categories like World, Sports, Business, and Sci/Tech using the AG News dataset from Kaggle.

[2]Features

- Text preprocessing: tokenization, stopword removal, and lemmatization
- TF-IDF vectorization for feature extraction (using unigrams and bigrams)
- Multiclass classification with Logistic Regression, Random Forest, and SVM
- Visualization of frequent words per category with word clouds
- Model evaluation with accuracy, precision, recall, and F1-score
- Interactive prediction function for new news headlines

[3]Tools & Libraries

- Python 3.x
- pandas
- scikit-learn
- matplotlib, seaborn
- wordcloud
- joblib
- re (regular expressions for text cleaning)

[4]Usage

1. Run the training notebook to preprocess data, train classifiers, and save the best model and vectorizer.
2. Use the prediction script or notebook to load the model and vectorizer and classify new input headlines.
3. Visualize category-wise word clouds to explore frequent words.

[5]Installation

Install dependencies using pip:

    pip install pandas scikit-learn matplotlib seaborn wordcloud joblib

[6]Future
- Deploy model as a Flask web app for live predictions
- Experiment with advanced models like XGBoost or neural networks
- Enhance preprocessing with additional NLP techniques

Credits:
Task provided by Elevvo Pathways as part of a learning program.
