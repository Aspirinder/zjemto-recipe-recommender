# Project ZjemTo

**Team:** Z2 · Artificial Intelligence lab, Collegium Da Vinci, 2026/2027 · group L2

## What it does

ZjemTo helps users discover recipes based on their food preferences,
available ingredients and allergies.

The system learns individual preferences through like/dislike feedback
and generates personalized recipe recommendations.

The Smart Fridge feature finds recipes based on available ingredients,
allowing up to two missing ingredient requirements.

## AI technique

The system uses content-based filtering with TF-IDF and cosine similarity.
This approach allows the system to represent recipes and user preferences as vectors
and recommend relevant recipes without requiring feedback from other users.

## Results

The original Food.com dataset contains 522,517 recipes and 1,401,982 reviews.
After data preprocessing, the recommendation engine was evaluated using
a catalog of 522,207 recipes and 150 user profiles.
Each algorithm generated 10 recommendations per user.

| Metric | Most Popular (Baseline) | Binary Jaccard | TF-IDF + Cosine |
|---|---:|---:|---:|
| Mean Cosine Similarity | 0.0827 | 0.2274 | **0.2942** |
| Novelty | 10.3624 | **19.7147** | 19.6989 |
| Intra-list Diversity | **0.9720** | 0.8160 | 0.7371 |
| Unique Recommendations | 14 | 1,110 | **1,409** |
| Catalog Coverage | 0.0027% | 0.2126% | **0.2698%** |
| Median Latency | **0.0126 ms** | 44.3132 ms | 37.0364 ms |
| P95 Latency | **0.0235 ms** | 52.7451 ms | 44.4188 ms |

TF-IDF with cosine similarity achieved the highest user profile similarity
and catalog coverage. Binary Jaccard achieved slightly higher novelty,
while Most Popular provided the highest intra-list diversity.

An additional performance test consisting of five runs on a single user
profile resulted in a median ranking time of 45.2711 ms.

Both experiments met the local performance target of generating
Top-10 recommendations in less than one second.

The latency measurements cover local ranking only and exclude network
communication, database queries and frontend rendering.

Cosine similarity measures agreement with the user profile rather than
independently validated prediction accuracy for future user preferences.

## How to run

### Online application

The application is available online and does not require local installation.
The frontend is hosted on GitHub Pages, while the backend and ML Engine
are deployed on Microsoft Azure.

**Live application:** https://mulatkasofi.github.io/zjemto/

**API documentation:** https://zjemto-api.azurewebsites.net/docs

### Running the backend manually

```bash
git clone https://github.com/Aspirinder/zjemto-recipe-recommender.git
cd zjemto-recipe-recommender/ZjemTo-API
pip install -r requirements.txt
python -m uvicorn main:app --port 8000
```

Requirements: Python 3.11, configured PostgreSQL database and a running
ML recommendation engine with a precomputed TF-IDF matrix.

Recommendations are returned in JSON format and displayed through
the web application.

## Team

- **Yahor Koval (31028)** — Project coordination, recommendation algorithms,
  TF-IDF, ML Engine, algorithm evaluation and cloud deployment of the
  recommendation service.

- **Anton Talmachou (31145)** — Data processing, PostgreSQL, Backend API,
  user preference learning, allergy filtering, Redis caching,
  Smart Fridge and database optimization.

- **Sofiya Krasouskaya (30999)** — Web application development,
  React and TypeScript, API integration, frontend deployment
  and project documentation.

## Documentation

- [Full Documentation (Polish)](docs/dokumentacja.md)
- [Full Documentation (English)](docs/dokumentacja_en.md)
- [Technical Abstract](docs/abstract_en.md)
- [Backend API and System Architecture](ZjemTo-API/README.md)
- [Data Processing](data-in-DB/README.md)
