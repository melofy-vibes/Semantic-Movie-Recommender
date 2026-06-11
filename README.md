# 🎬 Semantic Movie Recommender

A semantic movie recommendation system built using transformer embeddings, vector databases, and natural language search.

Instead of recommending movies based only on ratings or genres, this project understands the meaning of user queries and retrieves relevant movies using semantic similarity.

---

## 🚀 Features

### 🔍 Semantic Search

Describe a movie in natural language:

* "A sci-fi movie with space exploration"
* "A crime thriller with a detective"
* "An animated family movie"

The system converts both movie descriptions and user queries into embeddings and finds the most semantically relevant movies.

---

### 🤖 Embedding Model Comparison

Three Sentence Transformer models were evaluated:

| Model                      |
| -------------------------- |
| all-MiniLM-L6-v2           |
| all-mpnet-base-v2          |
| multi-qa-mpnet-base-dot-v1 |

Each model was stored in its own Chroma vector database and benchmarked using retrieval metrics.

---

### 📊 Evaluation Metrics

The models were compared using:

* Recall@K
* Precision@K
* Mean Reciprocal Rank (MRR)

Evaluation was performed on manually curated benchmark queries and relevant movie sets.

---

### 🏆 Best Performing Model

After testing multiple values of K:

**all-mpnet-base-v2** achieved the best overall balance between:

* Recall
* Precision
* MRR

This model was selected for the final recommendation dashboard.

---

### 🎛️ Interactive Gradio Dashboard

The final application provides:

✅ Natural language movie search

✅ Genre filtering

✅ Director filtering

✅ Actor filtering

✅ Release year filtering

✅ Runtime filtering

✅ Minimum IMDb rating filtering

✅ Movie poster gallery output

---

## 🗂️ Dataset

The project uses movie metadata including:

* Movie titles
* Genres
* Overviews
* Directors
* Cast members
* IMDb ratings
* Poster links
* Release years

---

## 🧠 Technologies Used

* Python
* Pandas
* LangChain
* ChromaDB
* Hugging Face Embeddings
* Sentence Transformers
* Gradio
* Matplotlib

---

## 📈 Model Evaluation

The project benchmarks multiple embedding models by measuring:

* Recall vs K
* Precision vs K
* MRR vs K

Example visualizations:

* Recall curves
* Precision curves
* MRR curves

These metrics help identify which embedding model retrieves relevant movies most effectively.

---

# 📚 Paper Reproduction Study

The repository also contains a second notebook:

`papers_method.ipynb`

This notebook reproduces and experiments with a recommendation approach inspired by an academic paper.

### Methodology

The approach combines:

* KMeans Clustering
* K-Nearest Neighbors (KNN)
* User-Based Collaborative Filtering
* Item-Based Collaborative Filtering

### Workflow

1. Cluster users/items using KMeans.
2. Restrict search space to cluster members.
3. Use cosine similarity KNN to find nearest neighbors.
4. Generate recommendations.
5. Evaluate using Precision@10 and Recall@10.

### Evaluation

The notebook compares:

* User-based recommender
* Item-based recommender

using train/test splits and retrieval metrics.

The original paper PDF used for reference is included in this repository.

---

## 📷 Screenshots

### Gradio Dashboard

![Dashboard](screenshots/dashboard.jpg)

### Recall vs K

![Recall vs K](screenshots/recall_plot.png)

### Precision vs K

![Precision vs K](screenshots/precision_plot.png)

### MRR vs K

![MRR vs K](screenshots/mrr_plot.png)

---

## 🚀 Installation

Clone the repository:

```bash
git clone git@github.com:melofy-vibes/Semantic-Movie-Recommender.git
```

Move into the project directory:

```bash
cd Semantic-Movie-Recommender
```

Install dependencies:

```bash
pip install -r requirements.txt
```
---

## ▶️ Running the Project

Open:

```bash
Semantic_recommender.ipynb
```

Run all cells to:

1. Build vector databases
2. Evaluate embedding models
3. Launch the Gradio dashboard

---

## 🎯 Future Improvements

* Hybrid recommendation system
* Larger benchmark datasets
* Additional embedding models
* RAG-based movie assistant
* User feedback learning
* Movie recommendation API

---

## 👩‍💻 Author

Mehraveh Goharshadi
Data Science & Machine Learning Enthusiast
