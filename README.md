# Fashion Product Search Engine

A complete search engine over **28,080 fashion products**: text processing, an inverted index, four ranking methods evaluated with standard IR metrics, and a Flask web app with an LLM summary of the results (RAG) and a web-analytics dashboard.

Final project of the *Information Retrieval and Web Analytics* course at Universitat Pompeu Fabra (2026), built in a team of three on top of the course's project template.

---

## What we built

| Part | Topic | Highlights |
|---|---|---|
| [1](project_progress/part_1) | Text processing & EDA | NLTK pipeline (normalisation, tokenisation, stop words, Porter stemming), handling of categorical and numeric fields, exploratory analysis of the catalogue |
| [2](project_progress/part_2) | Indexing & evaluation | Inverted index, conjunctive (AND) search, TF-IDF ranking, P@K, R@K, AP@K, F1@K, MAP, MRR and NDCG implemented from scratch, own relevance judgments |
| [3](project_progress/part_3) | Ranking & filtering | TF-IDF, BM25, a custom score and word2vec, compared side by side and evaluated; Doc2Vec experiment |
| [4](project_progress/part_4) | Web app, RAG & analytics | Flask search engine, LLM summary of the results with Groq, analytics collected in a star schema and shown in a dashboard |

## How it works

```mermaid
flowchart LR
    Q[User query] --> P[Pre-processing<br>NLTK]
    P --> I[Inverted index<br>AND search, OR fallback]
    I --> R{Ranking}
    R --> T[TF-IDF]
    R --> B[BM25]
    R --> O[Our score]
    T & B & O --> UI[Results page]
    UI --> G[RAG summary<br>Groq LLM]
    UI --> A[Analytics<br>queries, clicks, dwell time]
    A --> D[Dashboard]
```

## Ranking methods

| Method | Idea |
|---|---|
| TF-IDF + cosine | `(1 + log tf) · log(N/df)` with cosine similarity |
| BM25 | k1 = 1.2, b = 0.75 |
| **Our score** | 0.6 · normalised BM25 + 0.2 · title match + 0.15 · rating + 0.05 · discount, × 0.5 if out of stock |
| word2vec | Skip-gram embeddings (100 dimensions) averaged per document, cosine similarity |

## Results

Evaluation at cut-off 10 (Part 3):

| Method | MAP@10 (validation set) | MAP@10 (our 5 labelled queries) | mean NDCG@10 (our queries) |
|---|---:|---:|---:|
| TF-IDF | 0.785 | 0.780 | 0.848 |
| BM25 | **0.793** | 0.890 | 0.937 |
| Our score | 0.730 | **1.000** | **1.000** |
| word2vec | 0.701 | 0.922 | 0.952 |

BM25 is best on the course's validation queries, while our score, which also uses rating, discount and stock, ranks best on queries written from a shopper's point of view. The web app uses it as the default.

## Web app

- **Search** with a choice of ranking method; when no product contains every query word it falls back to OR instead of showing an empty page.
- **AI summary (RAG)** of the top results with Groq. Our improved version sends price, rating, discount and stock to the model, uses a stricter prompt that only allows products from the list, and skips the API call when there are no good results. It can be compared live with the template's baseline.
- **Web analytics**: every request, query and click (with dwell time via `navigator.sendBeacon`), physical sessions and search missions, stored in a star schema.
- **Dashboard** with KPIs (CTR, dwell time, queries per session, zero-result queries…) and Chart.js charts.

## Tech stack

Python · NLTK · pandas · NumPy · gensim · Flask · Jinja2 · Groq API · Chart.js · Jupyter

## How to run

```bash
python3 -m venv irwa_venv
source irwa_venv/bin/activate
pip install -r requirements.txt
```

1. Put `fashion_products_dataset.json` in `data/` (see [`data/README.md`](data/README.md)).
2. Notebooks: open `project_progress/part_X/partX.ipynb` and run all cells.
3. Web app: copy `.env.example` to `.env`, add a free [Groq API key](https://console.groq.com/keys) and run `python web_app.py`, then open http://localhost:8088.

Each part's folder has a README with the full details.

## Team

Xavier Gutiérrez Arnau, Pau Martínez and Mikel Areta.

Built on the [IRWA course template](https://github.com/irwa-labs/search-engine-web-app) (Apache License 2.0).
