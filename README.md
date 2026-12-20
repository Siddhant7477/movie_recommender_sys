# 🎬 Movie Recommendation System

A content-based Movie Recommendation System built using Python, Pandas, Scikit-learn and Streamlit. It recommends five similar movies based on the movie selected by the user.

## 🚀 Project Overview

This project uses content-based filtering to recommend movies by analysing similarities between movie features.

Users can select a movie from a dropdown menu and receive five similar movie recommendations.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Streamlit
- Pickle

## ⚙️ How It Works

1. Movie data is loaded using Pandas.
2. Movie features are processed to create numerical representations.
3. Cosine similarity is used to calculate similarity between movies.
4. The similarity matrix is saved using Pickle.
5. Streamlit provides an interactive interface.
6. The system recommends five similar movies based on the selected movie.

## 📂 Project Structure

movie_recommender_sys/
│
├── main.py
├── movies.pkl
├── similarity.pkl
├── requirements.txt
├── README.md
└── .gitignore

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Siddhant7477/movie_recommender_sys.git
