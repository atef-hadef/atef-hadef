<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Atef Ben Hadef · AI & Machine Learning Engineer" />

<br/>

<a href="https://github.com/atef-hadef">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=800&color=22D3EE&center=true&vCenter=true&width=720&height=36&lines=LSTM+predicting+turbofan+engine+failures+%E2%9C%88%EF%B8%8F;RAG+%2B+LangGraph+answers+with+citations+%F0%9F%93%84;FastAPI+%C2%B7+Docker+%C2%B7+CI+%C2%B7+tests+%E2%9C%85;From+raw+data+to+a+deployed+API+%F0%9F%9A%80" alt="Typing animation" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-atef--ben--hadef-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/atef-ben-hadef)
[![Open to work](https://img.shields.io/badge/Open_to_work-AI_%2F_ML_Engineer-22C55E?style=for-the-badge&logo=rocket&logoColor=white)](https://linkedin.com/in/atef-ben-hadef)
[![Location](https://img.shields.io/badge/Tunisia-Remote_%26_Relocation-6366F1?style=for-the-badge&logo=googlemaps&logoColor=white)](#)
![Profile views](https://komarev.com/ghpvc/?username=atef-hadef&style=for-the-badge&color=0EA5E9&label=PROFILE+VIEWS)

</div>

<br/>

## `$ whoami`

```python
class AtefBenHadef:
    role       = "AI & Machine Learning Engineer"
    education  = "Tek-Up University · Data Science & AI Engineering"
    based_in   = "Tunisia 🇹🇳  (open to remote & relocation)"
    languages  = ["Arabic", "French", "English"]

    focus = [
        "Deep learning for time series & predictive maintenance",
        "Retrieval-augmented generation & agentic LLM pipelines",
        "Shipping models as tested, containerised APIs",
    ]

    def principles(self):
        return {
            "evaluation": "split by entity, fit scalers on train only, no leakage",
            "metrics":    "honest numbers, reported on a held-out test set",
            "delivery":   "tests + Docker + CI before it's called done",
            "docs":       "every decision written down so a reviewer can follow it",
        }
```

<br/>

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

### ✈️ [Industrial PdM Copilot](https://github.com/atef-hadef/industrial-pdm-copilot)
**Predicts the Remaining Useful Life of turbofan engines** (NASA C-MAPSS FD001) and ranks a whole fleet by failure risk.

<table>
<tr>
<td align="center"><b>13.47</b><br/><sub>test RMSE (cycles)</sub></td>
<td align="center"><b>318.5</b><br/><sub>NASA score</sub></td>
<td align="center"><b>0</b><br/><sub>data leakage</sub></td>
</tr>
</table>

- 2-layer **LSTM** on 30-cycle windows × 14 sensors
- Split by engine, scaler fitted on train only
- **Streamlit** control-room dashboard

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

</td>
<td width="50%" valign="top">

### 📄 [NeuralDoc](https://github.com/atef-hadef/neuraldoc)
**Document intelligence API**: upload PDF / DOCX / TXT, search semantically, get **answers with citations**, flag off-topic documents.

<table>
<tr>
<td align="center"><b>RAG</b><br/><sub>LangGraph pipeline</sub></td>
<td align="center"><b>11</b><br/><sub>automated tests</sub></td>
<td align="center"><b>CI</b><br/><sub>GitHub Actions</sub></td>
</tr>
</table>

- **FAISS** cosine search, local `sentence-transformers`
- `retrieve → compose` graph with source citations
- **IsolationForest** anomaly scan, Docker Compose

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧭 [FlowPilot AI](https://github.com/atef-hadef/SMA_PFE) · <sub>end-of-studies project</sub>
**French-language assistant that turns a question into a live dashboard** over CRM, HR-leave and automation data.

- Intent classification + read-only data tools
- **Mistral**-generated dashboards with a safe fallback
- **n8n** workflows for CRM follow-ups

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

</td>
<td width="50%" valign="top">

### 💬 [Multi-platform Sentiment Analyzer](https://github.com/atef-hadef/deep_learning)
**Collects Reddit & Twitter opinions**, filters real reviews, classifies sentiment and summarises with an LLM.

- Fine-tuned **RoBERTa** classifier
- Custom **CNN** opinion detector
- REST API, PostgreSQL with in-memory fallback

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
</tr>
</table>

<details>
<summary><b>➕ More projects</b></summary>
<br/>

| Project | What it does | Stack |
|---|---|---|
| [Assistant_IA](https://github.com/atef-hadef/Assistant_IA) | RAG assistant over PDF & CSV files with Llama 3 on Groq | LangChain · FAISS · Streamlit |
| [alm_bank](https://github.com/atef-hadef/alm_bank) | Bank client risk visualisation + ML loan-risk prediction | React · TypeScript · scikit-learn |
| [scrape_mytek_tunisianet](https://github.com/atef-hadef/scrape_mytek_tunisianet) | Real-time laptop price scraper and comparison dashboard | Selenium · Python |
| [gestion_hotel](https://github.com/atef-hadef/gestion_hotel) | Hotel management web app: rooms, bookings, clients | Spring Boot · MySQL |
| [travel_agency](https://github.com/atef-hadef/travel_agency) | Flight & hotel booking platform with admin dashboard | Symfony · Docker |

</details>

<br/>

## 🧬 How I ship an ML system

```mermaid
flowchart LR
    A[(Raw data)] --> B[Cleaning &<br/>feature engineering]
    B --> C[Leakage-free<br/>split]
    C --> D[Model training<br/>PyTorch · sklearn]
    D --> E{Held-out<br/>evaluation}
    E -- not good enough --> B
    E -- validated --> F[FastAPI<br/>service]
    F --> G[Docker +<br/>GitHub Actions CI]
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

<table>
<tr>
<td width="140"><b>🤖 ML & DL</b></td>
<td>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

</td>
</tr>
<tr>
<td><b>🧠 LLM & RAG</b></td>
<td>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-4338CA?style=for-the-badge&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Mistral](https://img.shields.io/badge/Mistral_AI-FA520F?style=for-the-badge&logo=mistralai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white)

</td>
</tr>
<tr>
<td><b>⚙️ Backend & Data</b></td>
<td>

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-000000?style=for-the-badge&logo=symfony&logoColor=white)

</td>
</tr>
<tr>
<td><b>🚢 MLOps & Tools</b></td>
<td>

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</td>
</tr>
<tr>
<td><b>🎨 Front & Viz</b></td>
<td>

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

</td>
</tr>
</table>

<br/>

## 📈 GitHub activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=atef-hadef&theme=tokyonight&hide_border=true&background=0D1117&ring=22D3EE&fire=818CF8&currStreakLabel=22D3EE&sideLabels=94A3B8&dates=64748B" width="49%" alt="GitHub streak" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=atef-hadef&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=22D3EE&langs_count=8" width="49%" alt="Top languages" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=atef-hadef&bg_color=0D1117&color=94A3B8&line=22D3EE&point=818CF8&area=true&area_color=6366F1&hide_border=true&radius=8" width="98%" alt="Contribution graph" />

</div>

<br/>

## 🧭 Now building

```diff
+ industrial-pdm-copilot · phase 2 → MLflow tracking, FastAPI /predict, Docker, drift monitoring, CI
+ industrial-pdm-copilot · phase 3 → RAG copilot that cites maintenance manuals and drafts work orders
! Learning → GraphRAG · LLM fine-tuning (LoRA) · MLOps at scale
```

<br/>

<div align="center">

### 🤝 Let's build something that actually ships

I'm looking for **AI / ML Engineer** roles: remote, or relocation for the right team.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/atef-ben-hadef)
[![GitHub](https://img.shields.io/badge/Follow_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atef-hadef)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f1530,50:4338ca,100:06b6d4&height=110&section=footer" width="100%" alt="" />

</div>
