# Hi, I'm Tejas Sawant 👋

**AI & Data Engineer** · M.S. Applied Data Intelligence @ San José State University (GPA 3.9, May 2027) · San Jose, CA

I build production-minded AI and data systems: LLM apps grounded in real enterprise data, retrieval pipelines, agentic workflows, and the data platforms underneath them. Two years of pharma data engineering taught me that a silent wrong answer is the worst failure mode, so I measure before I optimize and enforce guardrails in code, not in prompts.

**Open to 2027 full-time roles:** AI / ML Engineer · AI Developer · Data Engineer · Software Engineer · Forward Deployed Engineer

[LinkedIn](https://www.linkedin.com/in/tejas-n-sawant/) · [tejasnandkishor.sawant@sjsu.edu](mailto:tejasnandkishor.sawant@sjsu.edu)

---

## 💼 Experience

**Data & AI Intern — BeOne Medicines** · San Carlos, CA · Jun – Aug 2026
- Built an **NL2SQL Intelligence Bot** that lets non-technical commercial and medical-affairs teams query Amazon Redshift in plain English, instead of filing analyst tickets. Production corpus: **400 tables and 30,000+ columns**.
- Diagnosed failing retrieval by measuring embedding separation, then rebuilt it: **hybrid BM25 + FAISS retrieval fused with Reciprocal Rank Fusion, plus LLM reranking**, two-level column retrieval and deterministic value resolution.
- Cut prompt size from **25–30K to ~10K tokens per question**. Added in-code SQL validation, an ambiguity gate that asks instead of guessing, and execution retries.
- Evaluated against a **60-question gold set** written by the medical-affairs team, with every query logged and labelled by outcome.
- *Azure OpenAI · FAISS · BM25 · Dataiku DSS · Amazon Redshift · Flask · Python · SQL*

**Programmer Analyst — Cognizant (client: Novartis)** · Pune, India · May 2023 – May 2025
- Processed **50–70M clinical records from 8–10 source systems** with PySpark pipelines handling **2–5M records/day**.
- Built a **Bronze → Silver → Gold medallion architecture** on Azure Databricks with Delta Lake, Delta Live Tables and Azure Data Factory, using watermark-based incremental ingestion and Delta MERGE upserts.
- Delivered the Novartis → Sandoz SharePoint migration, **3,000+ sites (500+ personally) at 97% accuracy with zero critical failures**. Rebuilt 50+ SPFx components in React and TypeScript and designed 30+ Power Automate workflows.
- Mentored **8+ new hires**.
- *PySpark · Azure Databricks · Delta Lake · ADF · SQL · React · TypeScript · Power BI · Azure DevOps*

---

## 🚀 Featured Projects

### [Semantic Job Matcher](https://github.com/SawantTej2912/Semantic_Job_Matcher): evaluation-first RAG
Upload a resume and get the best-matching postings from **~12,000 real jobs across 55 company boards**, plus a skill gap for each.
- Kafka ingestion into Postgres + pgvector, with three-level dedup (MinHash/LSH) and local `bge-base` embeddings.
- A frozen benchmark with **3,891 LLM-judge labels and 207 blind human grades**. Seven retrieval experiments were scored with bootstrap CIs, and only one change met its pre-registered rule and shipped.
- The privacy-first LLM layer does PII redaction before any model call, runs extraction locally on Llama 3.1 8B and applies a grounding check. **0/8** planted prompt injections succeeded.
- A measured skill-gap eval drove the opt-in Gemini path, which cut the hallucinated-skill rate **from 14.6% to 0.65%** and median latency from 34s to 1.65s.
- 259 pytest tests and GitHub Actions CI with an eval regression gate.
- *FastAPI · Kafka · PostgreSQL/pgvector · Sentence Transformers · Ollama · Gemini · Streamlit · Docker*

### [SignalForge](https://github.com/SawantTej2912/signal-forge): real-time NLP trade signals
Sentiment ingestion feeds a fine-tuned **FinBERT (F1 0.962)**, which produces trade signals.
- A Kafka pipeline with sub-30s end-to-end latency.
- An MLflow model registry with champion promotion.
- A React dashboard with backtesting: **+27.45% return and Sharpe 2.65** on AMD in backtest.
- *PyTorch · Hugging Face · Kafka · MLflow · FastAPI · React · PostgreSQL · Docker*

### [Gemma 4 Developer Agent](https://github.com/SawantTej2912/Gemma4-kaggle-comp): autonomous coding agent
A SWE-bench-style agent built on Gemma 4 with Google ADK. Given a GitHub-style issue and a frozen repo, it localizes the bug, edits with harness tools and submits a patch that must pass hidden tests (Kaggle competition).

### [Road Damage Detection](https://github.com/SawantTej2912/road_damage_detection): lightweight CV under a strict protocol
**▶ [Live demo](https://huggingface.co/spaces/SawantTej/road-damage-detection)** · [Model weights](https://huggingface.co/SawantTej/road-damage-yolo)

Crack and pothole detection on RDD2022 (**36K images, 6 countries**), with validation-only model selection and a one-shot frozen test.
- The research question was which single change helps a nano YOLO most per unit of compute. The answer was 800px input.
- Final model: YOLO11n @ 800px, **test mAP@0.5 0.530** at **9.9 ms** on a T4.
- The demo runs the model **entirely in your browser** with ONNX Runtime Web, so uploaded photos never leave the device.
- *PyTorch · Ultralytics YOLO · ONNX Runtime Web · Hugging Face · pytest*

### [LinkedIn Agentic Platform](https://github.com/SawantTej2912/linkedin-agentic-ai-platform): distributed systems + AI agents
A LinkedIn-style platform with member and recruiter workflows, event-driven analytics and polyglot persistence. Its LangGraph agents (Llama 3.1 8B via Ollama) handle resume parsing, candidate scoring, outreach drafting and career coaching. Load-tested at 100 concurrent users.
- *FastAPI · React · Kafka · MySQL · MongoDB · Redis · Docker · Kubernetes · LangGraph*

### [WikiRisk](https://github.com/SawantTej2912/WikiRisk): real-time edit-risk scoring at scale
A SparkML pipeline over **29GB+ / 11M+ rows** of Wikipedia revision history (**F1 0.848, recall 0.896**). It scores live edits with Spark Structured Streaming and explains them with GPT-4o-mini.
- *PySpark · Spark Structured Streaming · MLflow · FastAPI · Streamlit · MinIO*

### More projects
- [**DETR + Learnable Temperature Attention**](https://github.com/SawantTej2912/object-detection-transformer): replaced DETR's fixed attention scaling with a learnable per-layer temperature, giving a 25.4% loss reduction over 5 epochs. Includes a Gradio demo.
- [**Seller-Level Fraud Detection**](https://github.com/SawantTej2912/Seller-Level-Fraud-Detection): 300K transactions with seller-level risk aggregation. Tuned XGBoost reached PR-AUC 0.857 and ROC-AUC 0.971.
- [**Crypto Analytics Pipeline**](https://github.com/SawantTej2912/End-to-End-Crypto-Analytics-Pipeline): ELT with Airflow, Snowflake, dbt (tests and snapshots) and Superset dashboards.
- [**CliniqMCP**](https://github.com/SawantTej2912/CliniqMCP): a healthcare Model Context Protocol server for AI assistants, published on Smithery.
- [**Yelp-Style Platform**](https://github.com/SawantTej2912/yelp-prototype): a FastAPI + React app split into Kafka-backed microservices and deployed on AWS EKS.

---

## 🛠️ Skills

| | |
|---|---|
| **Languages** | Python · SQL · TypeScript · JavaScript · Java · Bash |
| **AI / LLM** | RAG · hybrid retrieval (BM25, FAISS, pgvector, RRF) · LangGraph · LangChain · MCP · Azure OpenAI · OpenAI · Anthropic · Gemini · Ollama · LLM evaluation & guardrails · Pydantic structured outputs |
| **ML / DL** | PyTorch · Hugging Face Transformers · scikit-learn · XGBoost · SparkML · Ultralytics YOLO · MLflow |
| **Data Engineering** | PySpark · Spark Structured Streaming · Kafka · Airflow · dbt · Delta Lake · Azure Databricks · Azure Data Factory · Snowflake · Redshift |
| **Backend & Frontend** | FastAPI · Flask · Spring Boot · REST · JWT · React · Redux Toolkit · Tailwind · Streamlit · Gradio |
| **Databases** | PostgreSQL · MySQL · MongoDB · Redis · SQLite |
| **Cloud & DevOps** | AWS (EKS, EC2, RDS, S3) · Azure · Docker · Kubernetes · Terraform · GitHub Actions · Azure DevOps |
| **Testing & Observability** | pytest · JUnit · Testcontainers · k6 · JMeter · OpenTelemetry · Prometheus · Grafana |

---

## 🎓 Education
- **M.S. Applied Data Intelligence**, San José State University · GPA 3.9 · expected May 2027
  *Machine Learning · Deep Learning · Generative AI · NLP · Distributed Systems · Big Data · Data Engineering · Data Warehousing*
- **B.E. Computer Science**, Savitribai Phule Pune University · 2023

---

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/tejas-n-sawant/) or at [tejasnandkishor.sawant@sjsu.edu](mailto:tejasnandkishor.sawant@sjsu.edu)
