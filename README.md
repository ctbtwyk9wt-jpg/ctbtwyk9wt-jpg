<p align="center">
  <img src="./assets/banner.svg" alt="Behruz Baxtiyorov — Backend and Applied AI Engineer. Python, FastAPI, AI/LLM pipelines, Computer Vision, Docker." width="100%" />
</p>

<h1 align="center">Behruz Baxtiyorov</h1>
<p align="center">
  <strong>Backend &amp; Applied AI Engineer</strong> · Tashkent, Uzbekistan<br/>
  Production Python backends, hybrid RAG systems, local-first AI pipelines, and real-time computer vision.
</p>

<p align="center">
  <a href="mailto:behruzbaxtiyorov636@gmail.com"><img src="https://img.shields.io/badge/Email-behruzbaxtiyorov636%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Behruz Baxtiyorov" /></a>
  <a href="https://www.linkedin.com/in/behruz-baxtiyorov-4735a21aa"><img src="https://img.shields.io/badge/LinkedIn-Behruz%20Baxtiyorov-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
  <a href="https://github.com/ctbtwyk9wt-jpg"><img src="https://img.shields.io/badge/GitHub-ctbtwyk9wt--jpg-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
</p>

---

## About / What I Build

I design and ship **production-oriented Python services** that connect APIs, data stores, and applied AI into systems people can actually run.

- **Machine learning on real data:** risk models with point-in-time features, out-of-time tests, calibration, and an honest account of what the score does not mean.
- **Backend engineering:** FastAPI services with PostgreSQL, SQLAlchemy 2.0, Alembic migrations, and Dockerized delivery.
- **Applied AI:** hybrid RAG with citation checks and eval gates, plus local LLM, speech, and video pipelines using Ollama, `faster-whisper`, and FFmpeg.
- **Computer vision:** real-time occupancy and activity analytics with YOLOv8, OpenCV, and RTSP camera feeds.
- **Civic tech:** Python hackathon work that turns open public data into reviewable risk signals.

The public work below is the fastest way to see how I approach risk models, APIs, retrieval systems, media pipelines, and CV services.

---

## Featured Public Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**oqim**](https://github.com/ctbtwyk9wt-jpg/oqim) | Fintech prototype: advances on state contracts in Uzbekistan, priced by a risk model built on a public history of 227k deals. Test AUC 0.846 on a later year, 0.764 among companies of the same age, and a README that explains the gap. A thousand simultaneous attempts to sell one contract: one goes through. | LightGBM, scikit-learn, FastAPI, PostgreSQL, Docker Compose |
| [**oqim-ledger**](https://github.com/ctbtwyk9wt-jpg/oqim-ledger) | The money core of Oqim: a small double-entry ledger with balanced, append-only, retry-safe postings, enforced by the database and tested under concurrency on real PostgreSQL. | Python, PostgreSQL, Hypothesis, `mypy --strict` |
| [**rag-eval-engine**](https://github.com/ctbtwyk9wt-jpg/rag-eval-engine) | Production hybrid RAG service with an automated eval harness: BM25 + PostgreSQL/`pgvector` retrieval fused by Reciprocal Rank Fusion, SSE streaming with citation verification, a Studio UI, and a CI regression gate for Recall@K, MRR, NDCG@K, and Groundedness. | FastAPI, BM25, PostgreSQL, `pgvector`, RRF, SSE, Docker Compose, `pytest` |
| [**cartoon-studio**](https://github.com/ctbtwyk9wt-jpg/cartoon-studio) | Local-first AI cartoon studio with a Google Flow-style SceneBuilder UI, LLM-assisted scripting, auto-subtitles, and multi-track FFmpeg rendering. Hardened with 69+ mocked `pytest` tests, PostgreSQL 16 CI, and a multi-stage non-root Docker image. [Live demo](https://cartoon-studio.apps.grok.bot). | FastAPI, PostgreSQL 16, SQLAlchemy 2.0, Alembic, Docker, Ollama, `faster-whisper`, FFmpeg |
| [**office-cv-analytics**](https://github.com/ctbtwyk9wt-jpg/office-cv-analytics) | Production occupancy analytics: modular YOLOv8 + OpenCV capture from RTSP or a built-in demo stream, ROI zone occupancy with IoU tracking, async Telegram alerts with cooldown, and a FastAPI observability API plus live dashboard. Ships with Docker and GitHub Actions CI. | YOLOv8, OpenCV, RTSP, FastAPI, Telegram Bot API, Docker, GitHub Actions |
| [**cleargov_hacathon**](https://github.com/ctbtwyk9wt-jpg/cleargov_hacathon) | Python civic-tech hackathon project for Uzbekistan public-procurement analytics and reviewable risk signals. | Python, FastAPI, PostgreSQL, Streamlit |

---

## Tech Stack

### Backend & Data

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge" alt="pgvector" />
  <img src="https://img.shields.io/badge/SQLAlchemy%202.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy 2.0" />
  <img src="https://img.shields.io/badge/Alembic-6C4F3D?style=for-the-badge&logo=alembic&logoColor=white" alt="Alembic" />
</p>

### AI / ML & Media

<p>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge" alt="LightGBM" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/faster--whisper-FF6F00?style=for-the-badge" alt="faster-whisper" />
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=ultralytics&logoColor=white" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg" />
</p>

### DevOps & Tooling

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black" alt="Ruff" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

## Engineering Focus

- Judging **models the way they will be used**: on later data, against simple baselines, in money as well as AUC.
- Shipping **production-grade APIs** with clear contracts, migrations, and containerized runtimes.
- Hardening **automated testing and CI/CD** so services stay releasable, including retrieval eval gates.
- Building **resilient AI and computer-vision pipelines** that keep working when models, media, or camera feeds get messy.

---

## Connect

- **Location:** Tashkent, Uzbekistan
- **Email:** [behruzbaxtiyorov636@gmail.com](mailto:behruzbaxtiyorov636@gmail.com)
- **LinkedIn:** [linkedin.com/in/behruz-baxtiyorov-4735a21aa](https://www.linkedin.com/in/behruz-baxtiyorov-4735a21aa)
- **GitHub:** [github.com/ctbtwyk9wt-jpg](https://github.com/ctbtwyk9wt-jpg)

Recruiters and engineers: email is the fastest way to reach me about machine learning, backend, applied AI, or computer-vision work.
