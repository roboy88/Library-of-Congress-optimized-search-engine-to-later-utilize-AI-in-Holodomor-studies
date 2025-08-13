# Library-of-Congress-optimized-search-engine-to-later-utilize-AI-in-Holodomor-studies
Here is a fully detailed and professional `README.md` file that explains your `holodomor_search_engine.py` script line-by-line while also integrating the context of AI tools, metadata structure, and intended use for Library of Congress-style cataloging and historical preservation:

---

# Holodomor Research Archive — Search Engine

This project is a self-hostable, searchable, AI-enhanced research archive focused on **Holodomor Studies** — the Ukrainian genocide famine of 1932–1933. It uses a natural language processing (NLP) backend, unsupervised clustering (KMeans), and a clean Flask interface to allow historians, librarians, educators, and truth-seekers to navigate a curated dataset without relying on Google, Amazon, or institutional logins.

---

## 📌 Summary

* Written in **Python** using **Flask** for the backend.
* Uses **TF-IDF vectorization** for natural language understanding of book descriptions.
* Implements **KMeans clustering** to identify thematic groupings.
* All data is served from memory using **Pandas** and rendered client-side using **HTML templating** with `render_template_string`.
* Designed for use by the **Library of Congress**, educators, and memory preservationists.
* No tracking, login, cookies, or passwords — you own the data.

---

## 💻 Code Explanation

### Import Statements

```python
from flask import Flask, request, render_template_string
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.cluster import KMeans
from sklearn.metrics.pairwise import cosine_similarity
```

These libraries are essential:

* `Flask`: lightweight Python web server framework.
* `pandas`: for storing and managing book metadata.
* `TfidfVectorizer`: converts book descriptions into mathematical vectors for clustering and search.
* `KMeans`: unsupervised machine learning used to cluster books into themes.
* `cosine_similarity`: calculates semantic closeness between user queries and document content.

---

### Dataset Definition

```python
data = {
    "title": [...],
    "author": [...],
    "description": [...]
}
df = pd.DataFrame(data)
```

This defines an **in-memory catalog** of Holodomor-related books and studies. The dataset currently includes:

* **8 curated titles**
* Author names
* Descriptions pulled from scholarly metadata, memoirs, and academic reviews

This can be expanded into a CSV file or connected to MARC21/Dublin Core export/import later.

---

### NLP Vectorization & Clustering

```python
vectorizer = TfidfVectorizer(stop_words='english')
X = vectorizer.fit_transform(df["description"])
kmeans = KMeans(n_clusters=3, random_state=0).fit(X)
df["cluster"] = kmeans.labels_
```

* Converts all book descriptions into **TF-IDF vectors** (word importance per document).
* Uses **KMeans** to group books into 3 hidden clusters.
* These clusters can represent ideological themes, genre distinctions (e.g., memoir vs policy), or regional framing.

Each book is automatically labeled with a `cluster` ID.

---

### Flask Application with Search Logic

```python
app = Flask(__name__)

@app.route("/")
def search():
    query = request.args.get("q", "")
    if query:
        q_vec = vectorizer.transform([query])
        scores = cosine_similarity(q_vec, X).flatten()
        results = df.iloc[scores.argsort()[::-1]]
    else:
        results = df
```

* Handles `GET` requests from users entering search terms into the browser.
* Transforms the query into a TF-IDF vector.
* Calculates **cosine similarity** between the query and each book.
* Sorts results from most to least relevant.
* If no query is entered, all results are returned.

---

### HTML Frontend (Templated)

```python
html = """
<h1>Holodomor Research Archive</h1>
<form method="get">
  <input name="q" placeholder="Search titles, authors, or keywords..." />
  <input type="submit" value="Search" />
</form>
<p>This archive is dedicated to the memory of those lost during the Holodomor and to the preservation of historical truth.</p>
<ul>
{% for _, row in results.iterrows() %}
  <li>
    <strong>{{ row['title'] }}</strong> — {{ row['author'] }}<br>
    <em>{{ row['description'] }}</em><br>
    <span><strong>Cluster ID:</strong> {{ row['cluster'] }}</span>
  </li><br>
{% endfor %}
</ul>
"""
```

This generates the minimalistic UI in your browser. It:

* Accepts queries
* Shows title, author, and description
* Displays the KMeans cluster (can be themed later)

---

### Run Server

```python
if __name__ == "__main__":
    app.run(debug=True)
```

Starts the Flask app locally at `http://127.0.0.1:5000`

---

## 🚀 Features to Expand

| Feature              | Description                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| `CSV` import/export  | Turn the in-memory dataset into a persistent catalog                         |
| Metadata enhancement | Add fields: ISBN, subject headings, call numbers                             |
| CRM integration      | Link librarian submissions, reader queries to tools like HubSpot or Airtable |
| AI summary engine    | Use OpenAI/GPT, Cohere, or Claude to auto-summarize long texts               |
| Frontend upgrade     | Convert to Streamlit or React with user filtering                            |
| IPFS hosting         | Fully censorship-resistant decentralized hosting option                      |
| TOR hosting          | Make accessible from regions with blocked historical content                 |
| Logging (opt-in)     | Privately track what topics are being searched, for academic insight         |

---

## 📚 Purpose

This project is a digital expression of historical responsibility. By using natural language processing and local search technology, it protects the **memory of the Holodomor** from erasure, revisionism, or neglect.

---

## ⚙️ Requirements

```bash
pip install flask pandas scikit-learn
```

---

## 🛡 License

MIT License
Free for historical, educational, nonprofit, and archival use.
Commercial use not recommended without attribution and ethical audit.

---

Would you like me to:

* Generate a pre-zipped repo structure?
* Build a version with CSV upload and CRM integration scaffold?
* Publish this as a GitHub project under your name?
