# 🧠 Mental Health Statement Classifier

An NLP-based text classification project that categorizes mental-health-related statements using **text similarity and cosine similarity scores**, rather than traditional supervised classification algorithms.

## 💡 Project Overview

This project implements a similarity-based classification approach that compares an input statement against predefined positive and negative reference review sets.

Using NLP preprocessing, text vectorization, and cosine similarity, the system calculates how closely an unseen statement matches each category and assigns a classification based on the similarity scores.

## 🧰 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- CountVectorizer
- Cosine Similarity

## 🔍 Methodology

The classification pipeline consists of four main stages:

**1. Text Preprocessing**
- Convert text to lowercase
- Remove punctuation and unnecessary characters
- Remove stopwords
- Apply stemming to normalize words

**2. Text Vectorization**
- Use `CountVectorizer` to convert textual data into numerical feature vectors.

**3. Similarity Computation**
- Calculate cosine similarity between an input statement and the predefined positive and negative reference review sets.

**4. Classification**
- Compare the similarity scores and assign the category corresponding to the higher similarity.

## 📂 Project Structure

```text
Mental-Health-Statement-classifier/
│
├── app.py
├── statement-classifier.ipynb
├── Combined Data.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/charithareddy336/Mental-Health-Statement-classifier.git
```

**2. Navigate to the project directory**

```bash
cd Mental-Health-Statement-classifier
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

## 🚀 Running the Project

The complete classification workflow and implementation are available in:

`statement-classifier.ipynb`

Open the notebook in VS Code or Jupyter Notebook and execute the cells to explore the preprocessing, vectorization, similarity computation, and classification workflow.

The project also includes `app.py` as the application entry point.

## 🎯 Key Highlights

- Similarity-based text classification.
- NLP preprocessing and text normalization.
- Bag-of-Words feature extraction using CountVectorizer.
- Cosine similarity for comparing textual representations.
- An alternative approach to conventional supervised classification.

## ⚠️ Disclaimer

This project is intended for educational and experimental NLP purposes. Its classifications should not be interpreted as clinical assessments or mental health diagnoses.
