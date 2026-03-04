# Hotel Recommendation System with NLP

This project implements a Content-Based Recommendation System developed to provide personalized hotel suggestions. By mathematically determining the similarity between hotel descriptions, amenities, and user preferences, the engine can suggest highly relevant accommodations.

## 🎯 Objective
To construct a recommendation engine that goes beyond simple filtering, utilizing Natural Language Processing to understand the textual context and attributes of various hotels, ultimately returning the best matches for a given query or referenced hotel.

## 🛠️ Technologies & Libraries
* **Language:** Python 3.x
* **Data Processing:** Pandas, NumPy
* **Natural Language Processing:** Scikit-Learn, NLTK
* **Similarity Metrics:** Scikit-Learn (Cosine Similarity)

## 🧠 Methodology
1. **Data Aggregation & Cleaning:**
   * Merging multiple data points (hotel names, locations, textual descriptions, and lists of amenities) into a unified descriptive feature.
   * Handling missing data and standardizing text casing.
2. **Text Vectorization:**
   * Implementing **TF-IDF (Term Frequency-Inverse Document Frequency)** vectorization. This technique evaluates how relevant a word is to a document within a collection, minimizing the impact of frequently occurring but contextually useless words.
3. **Similarity Computation:**
   * Calculating **Cosine Similarity** across the TF-IDF matrix. This geometric metric measures the cosine of the angle between two non-zero vectors, determining how similar two hotel descriptions are regardless of their document length.
4. **Recommendation Logic:**
   * Developing a functional querying mechanism: The user inputs a hotel they like, the system retrieves its index, looks up pairwise cosine similarity scores, sorts them in descending order, and returns the top `N` most similar hotels.

## 🚀 How to Run
1. Ensure required modules are installed: `pip install pandas numpy scikit-learn nltk`
2. Open `Hotel Recommendation System with Natural Language Processing.ipynb`.
3. Run the notebook to vectorize the hotel corpus and test the functionality of the recommendation query function.
