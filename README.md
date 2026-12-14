<div align="center">

# Hi, I'm Shrinidhi Kumar 👋

### AI/ML Engineer · Python Backend · LLM Applications

I build production LLM systems and the backends behind them, from voice agents that answer real phone calls to RAG pipelines that cite their sources.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-shrinidhi--kumar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shrinidhi-kumar/)
[![Email](https://img.shields.io/badge/Email-shrinidhikumar.2003%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shrinidhikumar.2003@gmail.com)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-shri171981-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/shri171981)

📍 Pune, India &nbsp;·&nbsp; 💼 Open to AI/ML and Python backend roles &nbsp;·&nbsp; ⚡ Available to join immediately

</div>

---

## 👨‍💻 About Me

I'm an AI/ML developer with 1.5 years of experience shipping LLM features to production. At **Atomic Loops** I work on a production AI phone assistant for a France-based, YC-funded startup and on an automated market-research platform.

I like work where the model is only one part of the system: provider fallbacks, evaluation, validation, slow queries and clean APIs matter as much as the prompt.

- 🎓 **BS in Data Science & Programming**, IIT Madras (CGPA 9.27)
- 🎓 **MSc in Data Science & Big Data Analytics**, MIT World Peace University (CGPA 8.91)
- 🏅 **Reliance Foundation Postgraduate Scholar 2024–25**, top 100 in India from 20,000+ applicants
- 🧑‍🏫 Session instructor for *Introduction to Python* at IIT Madras
- 🤖 I use Claude Code and other agentic tools every day, and I review every diff they write

---

## 🛠️ Tech Stack

| | |
|---|---|
| **AI & LLMs** | ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![OpenAI](https://img.shields.io/badge/Azure%20OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) RAG · Embeddings · MCP · PydanticAI · LoRA/PEFT |
| **ML & Deep Learning** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) NLP · Computer Vision · W&B · MLflow |
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) SQLAlchemy · Alembic · JWT/RBAC · pytest |
| **Frontend** | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vue](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Data** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) SQL (window functions, CTEs) · Power BI · Matplotlib · Seaborn |
| **Tools & Familiar With** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) Linux · C++ · Claude Code |

---

## 🚀 Main Projects

### 🎙️ AI phone assistant for car dealerships
*Atomic Loops · 2026 · production*

A France-based, YC-funded startup's assistant that answers dealership phone calls, books appointments and routes calls. The platform spans several backend services, 10+ CRM, dealer-management and telephony integrations, and a dashboard in 12 languages.

- Built a **three-tier LLM fallback chain** (Azure OpenAI France → Azure OpenAI Germany → Gemini) across 3 backend services. Timeouts were tuned from 100-run p95 benchmarks, so a provider outage is invisible to callers.
- Integrated the agent with CRM and dealer-management systems such as Zoho for customer recognition, call logging and lead creation.
- Cut a dashboard page load by about 60% (**8.4s → 3.4s** for a 1,000-user group) by removing an N+1 query, and fixed false booking confirmations.

`Python` `FastAPI` `Azure OpenAI` `Gemini` `STT/TTS` `CRM/DMS integrations`

### 📊 Market-research AI automation
*Atomic Loops · 2025–2026 · production*

A platform that generates full market-research reports: a knowledge base of **15 domains and 84 subdomains**, a 6-level valuation hierarchy, regional and country breakdowns, and 20+ report sections such as PESTEL, Porter's Five Forces and SWOT.

- Engineered the LLM pipeline for client research descriptions, cutting each from **6 hours to 2 minutes**.
- Built an internal-linking script using cosine-similarity search over title embeddings plus an n-gram sliding window, matching against **60,000 titles** in milliseconds. The links lifted multiple titles into the **top 10** search rankings.

`Python` `LLM pipelines` `Embeddings` `Semantic search`

---

## ⭐ Featured Projects

### 🧠 Emotion Classification: fine-tuned transformer ensemble
🏆 **Ranked 3rd and won the best project award** · 98/100 in the IITM project

5-class emotion detection. LSTM and GRU baselines reached **0.705 F1**; an ensemble of fine-tuned DeBERTa and RoBERTa models lifted it to **0.9012 F1**. Deployed as a Gradio app.

`PyTorch` `Hugging Face` `LLM fine-tuning` `Gradio` · [**Live demo →**](https://huggingface.co/spaces/shri171981/genai_sentiment_classifier)

### 🏋️ Fitness Tracker: log workouts in plain English
[**Repo →**](https://github.com/SHRI171981/fitness-tracker)

Type "3 sets of curls, 15kg, 15 reps" and a Gemini agent parses it, matches it to your existing exercises, prevents duplicates and saves it. Logging time dropped from **10s to 2s**. Built solo as three independently deployed services: a React frontend, a FastAPI backend and an MCP server that exposes the database as tools to the agent.

`FastAPI` `PostgreSQL` `React` `TypeScript` `MCP` `PydanticAI`

### 🧾 Coherence: restaurant management system
*Team of 4 · AI and backend lead*

Built the **invoice OCR engine** end to end: a FastAPI service using Gemini vision and PydanticAI that reads invoice images, maps vendor items to authorised SKUs, normalises units and prices, and validates the output against a Pydantic schema. Also built the revenue analytics pipeline (KPIs, trends, top and least performing items).

`FastAPI` `Gemini Vision` `PydanticAI` `Pydantic`

### 📚 AskMyDocs: RAG chatbot with citations
A RAG chatbot over the IITM BS handbook that answers only from the source and shows which sections it used. Heading-aware chunking keeps rules attached to their context, Qdrant stores citations next to the vectors, and a weak match returns "not found" **before** the LLM is called, so it never guesses.

`Python` `Gemini embeddings` `Qdrant` `FastAPI`

### 🙂 Face Similarity Search
[**Repo →**](https://github.com/SHRI171981/face-similarity-match)

CNN face detection, 128-dimensional embeddings, nearest-match search and a browser camera UI. Reaches **100% recall at a 0.6 distance threshold** with sub-second queries.

`FastAPI` `dlib` `NumPy`

### ♟️ Quoridor Bot
[**Repo →**](https://github.com/SHRI171981/quoridor-bot)

A Quoridor rules engine in **C++17**, exposed to Python through pybind11, wrapped in a FastAPI backend with a React frontend. The engine owns the rules (pawn jumps, wall placement, shortest-path checks, undo, replayable history) and the bots are built on top of it. Finished games are saved to PostgreSQL for replay.

`C++17` `pybind11` `FastAPI` `PostgreSQL` `React` `TypeScript`

---

<div align="center">

### 📫 Let's talk

Looking for AI/ML or Python backend roles. The fastest way to reach me is [email](mailto:shrinidhikumar.2003@gmail.com) or [LinkedIn](https://www.linkedin.com/in/shrinidhi-kumar/).

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=SHRI171981&layout=compact&hide_border=true" alt="Top languages" height="150"/>

</div>
