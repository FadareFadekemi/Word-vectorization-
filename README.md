# Word-vectorization-
NLP text classification project using spacy for text preprocessing, Gensim word vectorization for feature extraction and logistic regression for machine learning classification
# Text Classification with Gensim Word Embeddings

## 📌 Overview
This project demonstrates how to classify text using *Gensim* word embeddings for feature extraction.  
Instead of traditional bag-of-words or TF-IDF methods, this approach leverages dense vector representations that capture semantic meaning, improving model performance on NLP tasks.

## 📂 Dataset
- Source: [/kaggle/input/biodiversity/BiodiversityConservationDataset.csv]
- Task: Classify text into predefined categories.
- Preprocessing:
  - Lowercasing
  - Removing punctuation & stopwords
  - Tokenization

## 🛠 Methods
1. *Text Preprocessing* – Clean and prepare raw text for modeling.
2. *Word Embedding with Gensim* – Train or load a pre-trained embedding model to convert words into dense vectors.
3. *Feature Aggregation* – Average word vectors for each document to get fixed-length feature vectors.
4. *Classification Model* – Train a machine learning model (e.g., Logistic Regression) on the embeddings.
5. *Evaluation* – Measure accuracy and performance metrics on a test set.

## 📊 Results
| Model                   | Accuracy |
|------------------------ |----------|
| glove  embeddings + LR  | 83%      |




## 🚀 Installation & Usage
```bash
# Clone the repository
git clone https://github.com/FadareFadekemi/Word-vectorization-.git
cd Word-vectorization-

# Install dependencies
pip install -r requirements.txt
```

## 📦 Requirements

•	Python 
•	numpy
•	pandas
• spacy 
•	scikit-learn
•	gensim

## 💡 Key Takeaways

•	Word embeddings capture context and meaning better than traditional vectorizers.
•	Gensim provides flexible tools for training and using embedding models.
	

🔹 Author: Fadare Fadekemi

🔹 Built with ❤ for NLP practice and portfolio
