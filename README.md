# Spotify Song Recommendation

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange.svg)](https://scikit-learn.org/)

A content-based song recommendation engine that suggests similar tracks based on lyrical analysis.

## 📌 Project Overview

This project analyzes a dataset of over 50,000 songs to build a recommendation system. By processing the text of the lyrics using Natural Language Processing (NLP) techniques, the engine computes similarity scores to recommend tracks that are lyrically similar to a given song.

## 🛠️ Tech Stack

- **Data Processing**: `pandas`, `numpy`
- **Natural Language Processing**: `nltk` (tokenization, stopwords removal)
- **Vectorization**: `TfidfVectorizer` (Term Frequency-Inverse Document Frequency)
- **Similarity Computation**: `Cosine Similarity`
- **Visualization**: `matplotlib`, `seaborn`, `wordcloud`

## 🚀 Getting Started

### Prerequisites

Install the necessary Python libraries:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn wordcloud
```

### Dataset

The model is designed to work with the **Spotify Million Song Dataset** (or similar CSV format containing `artist`, `song`, and `text` columns).

> [!NOTE]
> Ensure the dataset path in the notebook (`spotify_song_recom.ipynb`) points to your local dataset file.

### Running the System

1. Clone this repository.
2. Open `spotify_song_recom.ipynb` in Jupyter.
3. Run the cells to preprocess data, generate visualizations, and test the recommendation engine.

## 📂 Repository Structure

- `spotify_song_recom.ipynb`: Interactive data pipeline and recommendation engine.
- `.gitignore`: Files excluded from version control.
