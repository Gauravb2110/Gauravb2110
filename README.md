# Hi, I'm Gaurav Borkar 👋

![M.Sc. Data Science](https://img.shields.io/badge/M.Sc.-Data%20Science-0D9488?style=flat-square)
![Focus: ML & Quant AI](https://img.shields.io/badge/Focus-ML%20%7C%20Privacy%20AI%20%7C%20Quant-0284C7?style=flat-square)
![Location: Pune, India](https://img.shields.io/badge/Location-Pune%2C%20India-1E293B?style=flat-square)
![Contact](https://img.shields.io/badge/Email-gauravborkar262%40gmail.com-10B981?style=flat-square&logo=gmail&logoColor=white)

**M.Sc. Data Science Scholar · Machine Learning Engineer · Quantitative Strategy Developer**

I build production-structured **Privacy-Preserving AI**, **Explainable ML**, **Time-Series Forecasting**, **RAG / Multi-Agent Systems**, and **rigorously audited Algorithmic Trading engines** — backed by real benchmarks, anti-leakage validation, automated tests, and interactive dashboards.

---

## ⭐ #1 Flagship Project — FedMed-DP-FL

### [Privacy-Preserving & Byzantine-Robust Federated Medical AI (`federated-dp-privacy-ml`)](https://github.com/Gauravb2110/federated-dp-privacy-ml)

5 hospitals collaboratively train a 30-day diabetes readmission model **without sharing a single patient record** (**`99,340`** clean UCI Diabetes 130-US encounters, zero `patient_nbr` leakage) + **4 real UCI Heart Disease hospitals** (`n=920`).

- **Near-Centralized Utility:** Retains **`98.9%–99.1%`** of pooled AUROC (`0.6707` FedAvg / `0.6721` FedProx vs `0.6783` centralized MLP).
- **Formal Differential Privacy:** Strictly monotonic cumulative Opacus RDP frontier (**`ε = 0.99 → 7.95`**, `δ = 1e-5`) + empirical **MIA privacy audits** (`AUC ≈ 0.496`).
- **Byzantine Hacker Defense:** **Multi-Krum** blocks **`100%`** of malicious hospital attacks across 4 attack types, recovering `sign_flip` from **`0.4971 → 0.6704` (`+0.1733` AUROC)**.
- **Engineering & VFX Dashboard:** **`46/46` pytest tests**, **GitHub Actions CI**, native **Flower `1.47`** app, and a **6-tab Obsidian Cyber-Clinical Streamlit dashboard** with live Canvas VFX, 10-round attack auto-replay, and downloadable HTML audit report.

| Privacy–Utility Pareto Frontier | Byzantine Attack × Defense Heatmap |
|---|---|
| ![Privacy Utility Pareto](https://raw.githubusercontent.com/Gauravb2110/federated-dp-privacy-ml/main/results/figures/03_privacy_utility_pareto.png) | ![Byzantine Heatmap](https://raw.githubusercontent.com/Gauravb2110/federated-dp-privacy-ml/main/results/figures/04_byzantine_heatmap.png) |

---

## ⭐ #2 Featured Project — AI Anomaly Agent

### [Automated Business KPI Anomaly Detection & Root-Cause Analyst (`ai-anomaly-agent`)](https://github.com/Gauravb2110/ai-anomaly-agent)

End-to-end **Excel / CSV KPI monitoring & alerting agent** that replaces static EDA notebooks with statistical anomaly detection, plain-English causal diagnosis, and automated HTML email alerts — **100% free offline execution** (with optional Ollama / Gemini Free Tier).

- **Ensemble Anomaly Engine:** Combines **Rolling Modified Z-Score (MAD)**, **Weekday-Adjusted Seasonal Z-Scores**, and **Scikit-learn `IsolationForest`** with finite-sample scale correction and practical-significance filtering to prevent alert fatigue.
- **Root-Cause & Impact Diagnosis:** Correlates simultaneous KPI shifts (e.g., *Checkout Error Rate `+1000.5%` → Conversion Rate `-58.3%` → `$-23,783` daily revenue impact*) into plain-English incident briefs and action checklists.
- **Interactive UI & Automated Alerts:** **Streamlit + Plotly** dashboard (with timeline `▶ Replay`, sensitivity presets, and custom Excel/CSV upload), **CLI runner**, **HTML/SMTP email dispatcher**, **`6/6` pytest**, and **GitHub Actions CI**.

| Live Streamlit Overview & Anomaly Timeline |
|---|
| ![AI Anomaly Agent Dashboard](https://raw.githubusercontent.com/Gauravb2110/ai-anomaly-agent/main/docs/dashboard_preview.png) |

---

## Visual Project Gallery

| Project | Highlights & Verified Outputs | Preview |
|---|---|---|
| **[`student-attendance-forecasting`](https://github.com/Gauravb2110/student-attendance-forecasting)** | 240-day M.Sc. attendance forecasting · ADF stationary (`p=0.0219`) · **Random Forest `3.45% MAPE` / `0.806 R²`** vs SARIMA & Holt-Winters | <img src="https://raw.githubusercontent.com/Gauravb2110/student-attendance-forecasting/main/charts/fig3_model_evaluation_comparison.png" width="320" alt="Attendance Forecast Benchmark" /> |
| **[`agri-xai-crop-recommender`](https://github.com/Gauravb2110/agri-xai-crop-recommender)** | 30 Indian crops (`3,600` rows) · **Random Forest `88.06%` / HistGB `88.47%`** accuracy · Agronomic XAI + Market Profit Ranking + What-If Simulator | <img src="https://raw.githubusercontent.com/Gauravb2110/agri-xai-crop-recommender/main/docs/images/01_model_benchmark.png" width="320" alt="Crop Recommender Benchmark" /> |
| **[`skillgap-career-ai`](https://github.com/Gauravb2110/skillgap-career-ai)** | ESCO NLP taxonomy + multi-source evidence scoring + 5-classifier benchmark (`1,200` students, `7` roles) + JobEdKG knowledge graph | <img src="https://raw.githubusercontent.com/Gauravb2110/skillgap-career-ai/main/docs/images/01_ml_benchmark.png" width="320" alt="SkillGap Career AI Benchmark" /> |
| **[`quant-pine-mql5-strategies`](https://github.com/Gauravb2110/quant-pine-mql5-strategies)** | 8.9-yr MGC futures audit (**`613,253`** 5m bars) · Blind OOS, DSR & CSCV PBO · **`0.887 → 1.251 Net PF`** (`9/9` positive years, `-10.14%` Max DD) | <img src="https://raw.githubusercontent.com/Gauravb2110/quant-pine-mql5-strategies/main/docs/images/01_variant_ablation.png" width="320" alt="MGC 8.9-Yr Quant Audit" /> |
| **[`supportgpt-rag-chatbot`](https://github.com/Gauravb2110/supportgpt-rag-chatbot)** | Local document Q&A RAG chatbot powered by **LangChain + FAISS + Google Gemini API** with Streamlit chat UI | <img src="https://raw.githubusercontent.com/Gauravb2110/supportgpt-rag-chatbot/main/docs/architecture.png" width="320" alt="SupportGPT Architecture" /> |
| **[`autonomous-trading-bot`](https://github.com/Gauravb2110/autonomous-trading-bot)** | OpenBB ingestion · Bull/Bear multi-agent debate · SL/TP risk manager · Paperclip governance · Alpaca routing & web console | <img src="https://raw.githubusercontent.com/Gauravb2110/autonomous-trading-bot/main/docs/architecture.png" width="320" alt="Autonomous Trading Bot Architecture" /> |
| **[`nexusforex-quant-engine`](https://github.com/Gauravb2110/nexusforex-quant-engine)** | FinGPT/FinRobot/Technical analyst trio · VaR (95%) & Kelly sizing · MT5 & QuantDinger execution + HTML tearsheets | <img src="https://raw.githubusercontent.com/Gauravb2110/nexusforex-quant-engine/main/docs/architecture.png" width="320" alt="NexusForex Architecture" /> |
| **[`college-erp-admission`](https://github.com/Gauravb2110/college-erp-admission)** | Modular **FastAPI + PostgreSQL** admissions, document verification, seat allocation, enrollment & payment lifecycle backend | <img src="https://raw.githubusercontent.com/Gauravb2110/college-erp-admission/main/docs/architecture.png" width="320" alt="College ERP Architecture" /> |
| **[`mfp-bot`](https://github.com/Gauravb2110/mfp-bot)** | Live **BTCUSDT Perpetuals** webhook bridge & FastAPI execution console deployed on Render (`mfp-bot-5ogv.onrender.com`) with drawdown guardrails | Live Console (Render) |

---

## Core Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Flower](https://img.shields.io/badge/Flower-FL-FFBE0B?style=flat-square&logoColor=black)
![Opacus](https://img.shields.io/badge/Opacus-DP--SGD-0F766E?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
`Statsmodels` · `FAISS` · `Pine Script v5/v6` · `MQL5` · `n8n`

---

> Open to **Data Science / ML Engineer / Applied AI / Quant Research** opportunities. Reach me at **gauravborkar262@gmail.com**.
