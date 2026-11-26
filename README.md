<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Atef Ben Hadef · AI & Machine Learning Engineer" />

<a href="https://github.com/atef-hadef">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=800&color=22D3EE&center=true&vCenter=true&width=760&height=40&lines=LSTM+that+predicts+jet-engine+failure+%C2%B7+RMSE+13.47;RAG+%2B+LangGraph+API+with+cited+answers+%C2%B7+CI+%2B+Docker;LLM+assistant+%2B+SHAP+lead+scoring+%C2%B7+60+backend+tests;From+raw+data+to+a+deployed%2C+tested+API" alt="What I build" />
</a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-atef--ben--hadef-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/atef-ben-hadef)
[![Open to work](https://img.shields.io/badge/Open_to_work-AI_%2F_ML_Engineer-22C55E?style=for-the-badge)](https://linkedin.com/in/atef-ben-hadef)
[![Remote](https://img.shields.io/badge/Tunisia-Remote_%26_Relocation-6366F1?style=for-the-badge)](#-tldr-for-recruiters)
![Profile views](https://komarev.com/ghpvc/?username=atef-hadef&style=for-the-badge&color=0EA5E9&label=PROFILE+VIEWS)

</div>

## ⚡ TL;DR for recruiters

<table>
<tr><td width="170"><b>🎯 Role</b></td><td><b>AI / Machine Learning Engineer</b>: deep learning, LLM & RAG systems, ML APIs in production</td></tr>
<tr><td><b>🎓 Background</b></td><td>Engineering degree in Data Science & AI, Tek-Up University (Tunisia)</td></tr>
<tr><td><b>💪 Strengths</b></td><td>Time-series deep learning · RAG & agentic pipelines (LangGraph) · FastAPI services · leakage-free evaluation · tests & CI</td></tr>
<tr><td><b>🧪 Proof</b></td><td>4 end-to-end projects below, each with <b>measured results</b>, <b>architecture</b> and <b>runnable code</b>: not just notebooks</td></tr>
<tr><td><b>🌍 Availability</b></td><td>Open to <b>remote</b> roles and <b>relocation</b> · Arabic · French · English</td></tr>
</table>

<br/>

## ⭐ Flagship · Industrial Predictive Maintenance Copilot

<div align="center">
  <a href="https://github.com/atef-hadef/industrial-pdm-copilot">
    <img src="https://github.com/atef-hadef/industrial-pdm-copilot/raw/main/assets/dashboard-demo.gif" width="92%" alt="Predictive maintenance dashboard demo" />
  </a>
</div>

<table>
<tr>
<td width="33%" valign="top">

**🧩 Problem**

Aircraft engines are serviced too early (wasted parts) or too late (failure risk). Goal: predict each engine's **Remaining Useful Life** from its sensors and rank a fleet by urgency.

</td>
<td width="33%" valign="top">

**🛠️ Approach**

2-layer **PyTorch LSTM** on 30-cycle windows × 14 sensors, piecewise-linear RUL target, split **by engine**, scaler fitted on train only, one shared inference module for evaluation *and* dashboard.

</td>
<td width="33%" valign="top">

**📊 Result**

**Test RMSE 13.47 cycles** · **NASA score 318.5** on the official C-MAPSS FD001 test set. Streamlit control room flags **26 critical / 9 warning** engines out of 100.

</td>
</tr>
</table>

> 💡 **Engineering insight:** scaling the RUL target to [0, 1] cut validation RMSE from **47 after 20 epochs** to **~16 by epoch 5**. Details in the [engineering decisions](https://github.com/atef-hadef/industrial-pdm-copilot#key-engineering-decisions).

<p>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" />
&nbsp;→&nbsp; <a href="https://github.com/atef-hadef/industrial-pdm-copilot"><b>View the repo</b></a>
</p>

<br/>

## 🚀 More case studies

<table>
<tr>
<td width="50%" valign="top">

### 🧭 [FlowPilot AI](https://github.com/atef-hadef/flowpilot-ai)
<sub>END-OF-STUDIES PROJECT · FULL-STACK AI</sub>

AI assistant for **CRM, HR-leave and workflow automation**. Ask in French, get a **generated dashboard** (KPIs, charts, recommendations).

| | |
|---|---|
| 🤖 **LLM** | intent classification → read-only data tools → dashboard spec (Mistral via OpenRouter, safe fallback) |
| 📈 **ML** | lead scoring, 5 models compared, **AUC 0.79**, **SHAP** explanations, **MLflow** registry |
| 🔐 **Security** | JWT + **28 fine-grained permissions** |
| ✅ **Quality** | **60 backend tests**, 17 React pages, n8n workflows |

`FastAPI` `React` `TypeScript` `PostgreSQL` `scikit-learn` `SHAP` `MLflow` `n8n`

</td>
<td width="50%" valign="top">

### 📄 [NeuralDoc](https://github.com/atef-hadef/neuraldoc)
<sub>RAG · DOCUMENT INTELLIGENCE API</sub>

Upload PDF / DOCX / TXT, **search semantically**, get **answers with citations**, and flag documents that don't belong.

| | |
|---|---|
| 🔎 **Retrieval** | FAISS cosine search, local `sentence-transformers` with offline fallback |
| 🧠 **Generation** | LangGraph `retrieve → compose` graph with source citations |
| 🚨 **Anomalies** | IsolationForest scan of the corpus |
| ✅ **Quality** | **11 tests**, **GitHub Actions CI**, Docker Compose (API + dashboard) |

`FastAPI` `LangGraph` `FAISS` `SQLAlchemy` `Docker` `pytest`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💬 [Multi-platform Sentiment Analyzer](https://github.com/atef-hadef/social-sentiment-analyzer)
<sub>NLP · DEEP LEARNING</sub>

Collects **Reddit & Twitter** opinions, filters real reviews, analyses sentiment and summarises trends.

- **RoBERTa** sentiment + fine-tuning pipeline
- **BART** summaries, optional LLM insights
- Async **FastAPI**, PostgreSQL, Docker Compose

`PyTorch` `Transformers` `FastAPI` `PostgreSQL` `Docker`

</td>
<td width="50%" valign="top">

### 📚 [Assistant IA](https://github.com/atef-hadef/Assistant_IA)
<sub>RAG · LLM APP</sub>

Ask questions in natural language about your **PDF or CSV files**; answers are grounded in the retrieved passages.

- LangChain + **FAISS** + Hugging Face embeddings
- **Llama 3** on Groq for fast generation
- Streamlit interface

`LangChain` `FAISS` `Llama 3` `Groq` `Streamlit`

</td>
</tr>
</table>

<details>
<summary><b>➕ Other projects (web & data engineering)</b></summary>
<br/>

| Project | What it does | Stack |
|---|---|---|
| [alm_bank](https://github.com/atef-hadef/alm_bank) | Bank client risk visualisation + ML loan-risk prediction | React · TypeScript · Python |
| [scrape_mytek_tunisianet](https://github.com/atef-hadef/scrape_mytek_tunisianet) | Real-time laptop price scraper and comparison dashboard | Selenium · Flask |
| [gestion_hotel](https://github.com/atef-hadef/gestion_hotel) | Hotel management: rooms, bookings, clients, services | Spring Boot · MySQL |
| [travel_agency](https://github.com/atef-hadef/travel_agency) | Flight & hotel booking platform with admin dashboard | Symfony · Docker |

</details>

<br/>

## 🧪 How I work: standards you can check in the code

| Standard | Why it matters | Evidence |
|---|---|---|
| **No data leakage** | Metrics that hold up in production | split by engine + train-only scaler → [`preprocess.py`](https://github.com/atef-hadef/industrial-pdm-copilot/blob/main/src/data/preprocess.py) |
| **One source of truth for inference** | The number on screen is the number measured | [`predict.py`](https://github.com/atef-hadef/industrial-pdm-copilot/blob/main/src/models/predict.py) shared by eval & dashboard |
| **Tested & automated** | Changes don't silently break things | [60 tests](https://github.com/atef-hadef/flowpilot-ai/tree/main/backend/tests) · [CI pipeline](https://github.com/atef-hadef/neuraldoc/blob/main/.github/workflows/ci.yml) |
| **Explainable ML** | Stakeholders can trust and audit predictions | [SHAP + MLflow artifacts](https://github.com/atef-hadef/flowpilot-ai/tree/main/ml/artifacts) |
| **Safe LLM usage** | The assistant reads data, never writes it | read-only tools + [permission model](https://github.com/atef-hadef/flowpilot-ai/blob/main/backend/app/core/permissions.py) |
| **Honest reporting** | No inflated numbers | limitations stated openly in the READMEs (single seed, synthetic data…) |

<br/>

## 🧬 From raw data to a shipped model

```mermaid
flowchart LR
    A[(Raw data)] --> B[Cleaning &<br/>feature engineering]
    B --> C[Leakage-free<br/>split]
    C --> D[Training<br/>PyTorch · sklearn]
    D --> E{Held-out<br/>evaluation}
    E -- not good enough --> B
    E -- validated --> F[FastAPI<br/>service]
    F --> G[Docker +<br/>CI]
    G --> H([Dashboard / users])

    classDef data fill:#0e7490,stroke:#22d3ee,color:#fff
    classDef model fill:#4338ca,stroke:#818cf8,color:#fff
    classDef ship fill:#047857,stroke:#34d399,color:#fff
    class A,B,C data
    class D,E model
    class F,G,H ship
```

<br/>

## 🧰 Tech stack

| Domain | Tools | Used in |
|---|---|---|
| **🤖 ML & Deep Learning** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square) | PdM Copilot · FlowPilot · Sentiment |
| **🧠 LLM & RAG** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-4338CA?style=flat-square&logo=langchain&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) ![Mistral](https://img.shields.io/badge/Mistral-FA520F?style=flat-square&logo=mistralai&logoColor=white) ![Llama](https://img.shields.io/badge/Llama_3-0467DF?style=flat-square&logo=meta&logoColor=white) | NeuralDoc · Assistant IA · FlowPilot |
| **⚙️ Backend & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) | every Python project |
| **🚢 MLOps & Delivery** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) | NeuralDoc · FlowPilot |
| **🎨 Front & Viz** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) | FlowPilot · PdM Copilot |

<br/>

## 🧭 Now building

```diff
+ PdM Copilot · phase 2 → MLflow tracking, FastAPI /predict, Docker, drift monitoring, CI
+ PdM Copilot · phase 3 → RAG agent that cites maintenance manuals and drafts work orders
! Learning      → GraphRAG · LLM fine-tuning (LoRA) · MLOps at scale
```

<br/>

## 📈 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=atef-hadef&theme=tokyonight&hide_border=true&background=0D1117&ring=22D3EE&fire=818CF8&currStreakLabel=22D3EE&sideLabels=94A3B8&dates=64748B" width="49%" alt="GitHub streak" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=atef-hadef&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=22D3EE&langs_count=8" width="49%" alt="Top languages" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=atef-hadef&bg_color=0D1117&color=94A3B8&line=22D3EE&point=818CF8&area=true&area_color=6366F1&hide_border=true&radius=8" width="98%" alt="Contribution graph" />

</div>

<br/>

<div align="center">

### 🤝 Hiring for AI / ML? Let's talk.

I turn models into **reliable, tested products**, from the first EDA to the API your team calls.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/atef-ben-hadef)
[![Flagship project](https://img.shields.io/badge/See_the_flagship_project-22D3EE?style=for-the-badge&logo=github&logoColor=0D1117)](https://github.com/atef-hadef/industrial-pdm-copilot)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f1530,50:4338ca,100:06b6d4&height=110&section=footer" width="100%" alt="" />

</div>
