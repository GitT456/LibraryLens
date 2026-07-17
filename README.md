# 📚 LibraryLens: Book Clustering and Analysis

## 🧠 Project Overview

LibraryLens is an unsupervised machine learning project that analyzes Goodreads books and groups them into meaningful clusters based on their metadata.

The goal of this project is not to predict book ratings or classify books into predefined categories. Instead, the main objective is to discover hidden patterns among books using features such as rating, number of pages, popularity, review count, publication year, language, and genre.

This project uses KMeans clustering to organize books into groups that share similar reading and popularity patterns.

---

## 📊 Dataset

The dataset used in this project is a Goodreads books dataset with genre information.

It includes useful book metadata such as:

- Book title
- Author
- Average rating
- Number of pages
- Ratings count
- Text reviews count
- Language code
- Publication date
- Publisher
- Genres

This dataset is suitable for clustering because it contains both numerical and categorical features.

---

## 🎯 Problem Statement

The main problem of this project is to discover meaningful groups of books based on their metadata.

In simple words, this project tries to answer the following question:

**Can we group Goodreads books into meaningful clusters using features such as genre, rating, popularity, language, publication year, and number of pages?**

Since this is a clustering project, there is no target column and no predefined correct label. The model tries to find natural groups in the data.

---

## 🧹 Data Cleaning & Preprocessing

Before building the model, the dataset was cleaned and prepared.

The following preprocessing steps were applied:

- Unnecessary identifier columns such as `Book Id`, `isbn`, and `isbn13` were removed.
- Books without genre information were dropped.
- Publication year was extracted from the publication date.
- The first genre was selected as the main genre.
- Invalid values in numerical columns were handled.
- Missing numerical values were filled using the median.
- Log transformation was applied to ratings count and text reviews count.
- Numerical features were scaled.
- Categorical features were encoded using OneHotEncoder.

These steps helped make the dataset cleaner and more suitable for KMeans clustering.

---

## 🏗️ Feature Engineering

The final model used both numerical and categorical features.

### Numerical Features

- `average_rating`
- `num_pages`
- `log_ratings_count`
- `log_text_reviews_count`
- `publication_year`

### Categorical Features

- `language_code`
- `main_genre`

The count-based features were transformed using logarithm because ratings count and text reviews count had very large value ranges.

---

## 🤖 Machine Learning Model

The main algorithm used in this project was:

### KMeans Clustering

KMeans was selected because it is a simple, popular, and effective algorithm for unsupervised clustering tasks.

Different values of `k` were tested using the following evaluation metrics:

- Silhouette Score
- Davies-Bouldin Score
- Calinski-Harabasz Score

After testing different values of `k`, the final number of clusters was selected as:

```python
k = 5
```

This value provided a good balance between model performance and interpretability.

---

## 📈 Model Evaluation

The final KMeans model achieved the following results:

| Metric | Score |
|---|---:|
| Silhouette Score | 0.2219 |
| Davies-Bouldin Score | 1.2660 |
| Calinski-Harabasz Score | 2948.13 |

The Silhouette Score is moderate, which is expected because books can be similar in many different ways. Also, the model uses a combination of numerical and categorical metadata, not full text descriptions.

The results are still useful because the clusters can be interpreted based on book length, popularity, rating behavior, publication year, language, and genre.

---

## 🧩 Cluster Interpretation

After training the final KMeans model, five clusters were identified.

### 📦 Cluster 0: Long / Box Set High-Rated Books

This cluster contains long books, collections, and box sets with high average ratings.

Books in this group usually have a high number of pages and are often well-rated by readers.

Examples from this cluster include long collections, fantasy box sets, religious books, and historical series.

---

### 🏛️ Cluster 1: Classic Academic & Historical Books

This cluster contains older books, academic works, historical books, religious texts, and classic materials.

The average publication year in this cluster is lower than in the other clusters, which means these books are generally older.

This cluster is not based on one single topic, but it includes books with similar classic, academic, or historical characteristics.

---

### 🌱 Cluster 2: Short High-Rated Niche Books

This cluster contains shorter books with relatively high average ratings but lower popularity and fewer reviews.

Books in this group are often more niche or specialized. They may not be very popular, but the readers who rated them generally gave good scores.

This group includes books from different subjects such as religion, health, collectibles, juvenile fiction, and biography.

---

### 💥 Cluster 3: Highly Popular Comics & Graphic Novels

This cluster contains highly popular and highly reviewed books, especially comics, graphic novels, manga, humor books, and sequential art.

This is one of the clearest clusters in the project because many sample books belong to similar visual storytelling categories.

Books in this cluster have the highest ratings count and text reviews count.

---

### 📖 Cluster 4: Mixed Fiction / Lower-Rated Books

This cluster contains a mix of fiction, classics, history, mystery, adventure, drama, and thriller books.

Compared to the other clusters, this group has the lowest average rating.

The books are not necessarily from one single genre, but they share a similar metadata pattern with average length, moderate popularity, and lower reader satisfaction.

---

## 🔍 Key Insight

The clusters are not based only on book topics.

Since the model uses metadata such as rating, number of pages, popularity, publication year, language, and main genre, some clusters contain books from different subjects but with similar reading and popularity patterns.

This means the clustering is metadata-based rather than purely topic-based.

---

## ✅ Final Conclusion

In this project, Goodreads books were analyzed and grouped using unsupervised machine learning.

The final KMeans model divided the books into five meaningful clusters:

- Long / Box Set High-Rated Books
- Classic Academic & Historical Books
- Short High-Rated Niche Books
- Highly Popular Comics & Graphic Novels
- Mixed Fiction / Lower-Rated Books

The results show that KMeans clustering can be useful for exploring book datasets and discovering hidden patterns in book metadata.

Although the clusters are not purely based on topic, they provide meaningful insights into how books differ in terms of popularity, rating behavior, length, genre, language, and publication characteristics.

Overall, this project shows how unsupervised learning can help organize books into understandable groups without using predefined labels.

---

## 🛠️ Tools & Libraries

This project was built using:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📌 Project Type

This is an unsupervised machine learning project focused on:

- Data cleaning
- Exploratory data analysis
- Feature engineering
- KMeans clustering
- Cluster evaluation
- Cluster interpretation
