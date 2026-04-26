
# 🎧 Spotify Track Genre Classification

A machine learning project that predicts the genre of a song using Spotify audio features such as danceability, energy, tempo, and valence.

---

## 📌 Overview

Music genre classification is a key component in modern recommendation systems. This project applies supervised machine learning techniques to classify songs into genres based on their audio characteristics.

It explores how effectively numerical audio features can capture subjective concepts like music genres.

---

## 🎯 Problem Statement

Given a set of Spotify audio features, predict the genre of a track.

### Applications:

* 🎵 Music recommendation systems
* 📂 Automatic playlist generation
* 🤖 Personalized listening experiences

---

## 📊 Dataset

* Source: Spotify dataset
* Features used:

  * Danceability
  * Energy
  * Loudness
  * Tempo
  * Acousticness
  * Speechiness
  * Valence
  * Duration
  * Popularity
* Target: Genre label

---

## 🧪 Exploratory Data Analysis (EDA)

* Analyzed feature distributions and relationships
* Identified correlations between audio features
* Observed overlapping patterns across genres

**Key Insight:**
Some genres share similar audio characteristics, making classification a non-trivial task.

---

## 🤖 Models Used

* Logistic Regression
* Random Forest Classifier

---

## 📈 Evaluation Metrics

* Accuracy
* Confusion Matrix
* Precision and Recall

---

## 🏆 Results

* **Best Model:** Random Forest
* **Accuracy:** 32.33%

### Observations:

* Features like **energy** and **danceability** significantly influence predictions
* Genre overlap leads to some misclassification
* Tree-based models perform better due to handling non-linear relationships

---

## ⚙️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 🚀 How to Run

git clone https://github.com/rajanyaganguli/Spotify_Track_Genre.git
cd Spotify_Track_Genre
pip install -r requirements.txt
python main.py

---

## 📁 Project Structure

Spotify_Track_Genre/
│── data/
│── notebooks/
│── src/
│── models/
│── README.md
│── requirements.txt

---

## 🔮 Future Improvements

* Deploy using Streamlit for real-time predictions
* Perform hyperparameter tuning for better accuracy
* Try advanced models (XGBoost / Neural Networks)
* Integrate Spotify API for live data

---

## 👤 Author

Rajanya Ganguli
-GitHub: https://github.com/rajanyaganguli

---

## ⭐ If you found this useful, consider giving it a star!
