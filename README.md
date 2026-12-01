# Hi, I'm Gary Zhou 👋

**Data Science & Computer Science @ NYU | Machine Learning | Data Engineering | Applied AI**

I'm an undergraduate student at New York University, studying Data Science and Computer Science, with an expected graduation date of May 2027.

I enjoy building end-to-end data and AI systems, combining statistical reasoning, scalable data infrastructure, machine learning, and software engineering to solve real-world problems.

## Projects

### Data Engineering & Responsible Machine Learning

#### [Home Credit Lakehouse Audit](https://github.com/GZ0012/home-credit-lakehouse-audit)

A research-oriented audit of two credit-risk modeling pipelines based on the 2024 Home Credit Kaggle competition.

- Built a Bronze–Silver–Gold lakehouse on Azure Databricks using Delta Lake and Unity Catalog.
- Integrated 17 raw tables into case-level feature engineering pipelines covering approximately 1.5 million credit applications.
- Reconstructed two preprocessing approaches and developed LightGBM modeling pipelines.
- Audited pre-existing group disparities across age, gender, and family status.
- Next steps: investigate technical bias introduced by preprocessing and emergent bias over time.

**Research question:** How do data processing and model design decisions influence algorithmic fairness?

**Stack:** Python · SQL · PySpark · Azure · Databricks · Delta Lake · LightGBM

### Applied AI & LLM Systems

#### [Experiment Diagnostic AI](https://github.com/GZ0012/experiment_ai_workflow_design)

An AI-assisted experiment diagnostic and causal inference workflow that combines deterministic statistical checks with weighted AI reasoning.

- Evaluates randomization, sample ratio mismatch, covariate balance, treatment compliance, attrition, interference, and statistical power.
- Designs conditional routing toward randomized or quasi-experimental methods based on diagnostic findings and identification assumptions.
- Explores methods including ITT, instrumental variables, CUPED, difference-in-differences, propensity scores, and doubly robust estimation.

**Focus:** Experimentation · Causal Inference · Statistical Diagnostics · AI Workflow Design

#### [Financial RAG System](https://github.com/GZ0012/llm-finance-rag)

A retrieval-augmented generation system for question answering over earnings reports, financial statements, and other financial documents.

- Supports PDF, DOCX, TXT, and Markdown ingestion, including financial table extraction.
- Implements adaptive semantic chunking, sentence embeddings, and persistent FAISS vector indexing.
- Uses outlier-aware retrieval and modular prompts to improve answer grounding.
- Records retrieved context and responses for reproducibility and debugging.

**Stack:** Python · SentenceTransformers · FAISS · OpenAI API · scikit-learn · pdfplumber

#### [Data Analysis Agent](https://github.com/GZ0012/data-analysis-agent)

An exploratory project aimed at automating the end-to-end data analyst workflow.

- Planned workflow: data ingestion, data processing, statistical analysis, and AI-generated reports.
- Goal: integrate traditional data analysis with LLM-assisted reasoning and repeatable automation.

**Status:** Planned / exploratory

### Quantitative Research & Classical Machine Learning

#### [Quantitative Research Toolkit](https://github.com/GZ0012/quant-research-toolkit)

A modular quantitative research and strategy backtesting framework using historical financial market data.

- Includes sample one-minute Nasdaq-100 futures (NQ) OHLCV data.
- Implements EMA crossover, MACD momentum, and RSI mean-reversion strategies.
- Supports parameter grid search, timeframe resampling, and detailed trade logs.
- Evaluates cumulative returns, Sharpe ratio, maximum drawdown, and win rate.

**Stack:** Python · pandas · NumPy · Time Series Analysis · Backtesting

#### [Spotify Genre Classification](https://github.com/GZ0012/Spotify-Genre-Classification)

A supervised machine learning experiment comparing music genre classification models using Spotify audio features.

- Benchmarks Random Forest and Linear SVM with and without PCA dimensionality reduction.
- Evaluates accuracy, multiclass ROC-AUC, and confusion matrices.
- Examines nonlinear feature interactions and the effect of dimensionality reduction on classification performance.

**Stack:** Python · scikit-learn · pandas · NumPy · PCA · Matplotlib

### Backend Engineering & Automation

#### [Warframe Discord Bot](https://github.com/GZ0012/Warframe_discord_bot)

A modular, asynchronous Discord application providing game utilities and real-time in-game market information.

- Integrates external APIs for market prices, relic availability, game events, and world cycles.
- Implements scheduled synchronization, event-driven reminders, and persistent SQLite state.
- Uses separate modules for commands, background jobs, market integration, and core services.
- Emphasizes reliable state management, deduplication, and extensibility.

**Stack:** Python · discord.py · SQLite · REST APIs · Async Programming

### [GitHub Profile](https://github.com/GZ0012/GZ0012)

This repository maintains my GitHub profile README and serves as an index of my projects, technical interests, and professional experience.

## Industry Experience

**Xiaohongshu (RED) — AI Data Analysis Intern**

- Supported user acquisition, sharing growth, and user reactivation teams.
- Conducted funnel analysis, user segmentation, and A/B testing.
- Built three automated AI workflows for daily reporting, anomaly monitoring, and metric analysis.
- Collaborated with backend, mobile, and data engineering teams on experiment design and metric implementation.

**ByteDance — Data Analyst Intern**

- Developed SQL and Python data processing workflows.
- Built dashboards and supported product analytics and retention analysis.

## Technical Skills

**Programming**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Machine Learning & Statistics**

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-339933?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-EE8B00?style=flat-square)

pandas · NumPy · Statsmodels · Statistical Modeling · A/B Testing · Causal Inference · Time Series Analysis

**Data Engineering & Cloud**

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD8?style=flat-square)

ETL · Medallion Architecture · Feature Engineering · Unity Catalog · Distributed Data Processing

**Applied AI & Development**

RAG · FAISS · LLM APIs · AI Agents · Prompt Engineering · Workflow Automation · Git · Jupyter · REST APIs · SQLite

## Research & Learning Interests

- Data-centric AI, algorithmic fairness, and model interpretability
- Recommendation and ranking systems
- Machine learning system design and MLOps
- Real-time data processing with Kafka and Flink
- Reliable AI agents and LLM evaluation

## Opportunities

Open to 2027 internship and full-time opportunities in Machine Learning Engineering, Data Science, Data Engineering, and Applied AI, as well as research collaborations in responsible machine learning.

---

*I am interested not only in how models perform, but also in how data, infrastructure, and design decisions shape their real-world behavior.*
