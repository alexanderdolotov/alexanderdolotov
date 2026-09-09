# Alex Dolotov

[LinkedIn](https://www.linkedin.com/in/alexdolotov/) · [GitHub](https://github.com/alexanderdolotov) · [tesseractanalytics.ai](https://tesseractanalytics.ai)

Machine learning and platform engineer with 15 years of experience building complete data and ML systems end-to-end.

* **Data Architecture:** Engineered enterprise data platforms, DAG-based schedulers, and entity resolution systems for million-record graphs.
* **Applied ML & GenAI:** Deployed semantic layers, developed natural-language-to-SQL engines, and fine-tuned open-weight LLMs for structured extraction.
* **Quantitative Systems:** Architected systematic market-neutral equity strategies processing terabytes of data with live execution.
* **Statistical Modeling:** Applied econometrics and custom time-series forecasting to production systems, incorporating fixed-effects panel methods and significance testing.
* **Technical Leadership:** Built and managed engineering teams from the ground up, authoring enterprise architecture, data modeling standards, and SLA frameworks.

---

## Selected Projects

### 📊 [Open Terminal](https://github.com/alexanderdolotov/open-terminal)

Live multi-user financial research platform over SEC filings for 10,000+ public companies.

* Built a natural-language-to-SQL engine over DuckDB grounded in a YAML semantic layer encoding table grain, join paths, and dialect-specific hints to suppress LLM failure modes.
* Deployed self-hosted open-weight LLMs for structured extraction and classification from 10-K filings.
* Architected a low-latency pipeline: ClickHouse batch preprocessing → Parquet → embedded DuckDB.
* Configured Flask/Gunicorn behind CloudFront and WAF with thread-local connections and load-shedding.
* **Stack:** Python · DuckDB · ClickHouse · Flask · Ollama · AWS

### 📈 [ML StatArb Platform](https://tesseractanalytics.ai/statarb.html)

Systematic market-neutral equity strategy spanning a 12,000-ticker universe.

* Engineered the complete ML and data stack, acquiring and normalizing 25 years of minute-resolution market data.
* Developed a signal combining deep neural networks, LightGBM, and KNN retrieval over PCA-whitened embeddings.
* Built a live execution system logging all signals and trades in PostgreSQL, processing 10 TB of data per training epoch.
* Deployed containerized monitoring via Kubernetes, instrumented with Prometheus and Grafana.
* **Stack:** Python · PyTorch · PostgreSQL · Kubernetes · Docker

### 🔬 [Market-Labeled LLM Fine-Tuning](https://github.com/alexanderdolotov/llm_financial_news_market_data)

Research evaluating open-weight LLMs against market-derived labels using strict temporal holdouts.

* Engineered a pipeline mapping 205K+ financial articles to next-day price reactions via ClickHouse, replacing human annotation.
* Fine-tuned Llama-3.2-3B and Qwen3-4B against zero-shot baselines on temporal holdouts (2021–2024 train, 2025–2026 test).
* Evaluated models using AUC, multiple-comparison-corrected precision sweeps, and significance testing.
* Diagnosed and documented cross-model failure modes related to label-vocabulary priors under weak task signals.
* **Stack:** PyTorch · Unsloth · Ray · MLflow · ClickHouse · Prometheus/Grafana

### 🤖 [Agentic LLM System](https://github.com/alexanderdolotov/openrpg)

Autonomous agent framework prioritizing execution reliability.
* Fun open world RPG game hobby project where NPCs think and act for themselves using agentic LLM and interact with player and environment
* Fine-tuned Llama-3.2-3B using LoRA, increasing schema-constrained tool-calling accuracy from 74% to 82%.
* Architected a planner-executor agent framework decoupling high-level reasoning from tactical execution.
* Implemented a strict target registry system to handle unrecognized identifiers programmatically, eliminating hallucinations.

### 📊 [Econometrics & Panel Data Analysis](https://github.com/alexanderdolotov/meritocracy_project)

Pre-registered econometric study analyzing wealth inequality and norm violations.

* Analyzed 322K+ survey responses across 104 countries using weighted least squares regression.
* Applied country and wave fixed effects, cluster-robust standard errors, and cross-level interactions.
* Validated primary hypotheses using Holm-corrected confirmatory family tests and documented effect sizes.

---

## Technical Stack

`Python` `SQL` `PyTorch` `DuckDB` `ClickHouse` `Snowflake` `dbt` `Ray` `MLflow` `Docker` `Kubernetes` `AWS` `Linux`
