# Alex Dolotov

**Machine learning and platform engineer.** 15 years building complete systems end to end — data acquisition, training infrastructure, models, serving, and monitoring.

Currently a Senior Data Engineer at Workstream, building production ML and semantic-layer infrastructure. Previously built an enterprise data platform from scratch, including a 100K-line code-generation engine and a DAG-based job scheduler that independently arrived at what dbt and Airflow later standardized.

Based in BC, Canada. Open to U.S. relocation — Canadian citizen, TN visa eligible.

---

## What I'm working on

### 📊 [Open Terminal](https://github.com/alexanderdolotov/open-terminal)
An open-source, Bloomberg-style financial research platform for individual investors. Live multi-user web app over SEC filings for 10,000+ public companies.

- Natural-language-to-SQL over DuckDB, grounded in a YAML semantic layer that encodes table grain, join paths, and dialect-specific hints to suppress common LLM failure modes
- Self-hosted open-weight LLMs for structured extraction from 10-K filings
- ClickHouse batch preprocessing → Parquet → embedded DuckDB for millisecond live queries
- Flask/Gunicorn behind CloudFront and WAF, with thread-local connections and load-shedding on background writes

**Stack:** Python · DuckDB · ClickHouse · Flask · Ollama · AWS

---

### 🔬 [Market-Labeled LLM Fine-Tuning](https://github.com/alexanderdolotov/llm_financial_news_market_data)
Research on whether financial news text predicts price direction — with labels derived from **actual next-day price reaction** rather than human sentiment annotation.

- 205K+ articles labeled from market data via ClickHouse, LLM-based ticker disambiguation, and price-scaffold joins handling weekends, holidays, and pre/post-market publication
- LoRA fine-tunes of Llama-3.2-3B and Qwen3-4B, evaluated against naive majority-class and zero-shot baselines on strict temporal holdouts
- AUC with confidence intervals, significance testing, and multiple-comparison correction throughout
- **Findings are largely negative, and reported as such** — including a cross-model failure mode where both base models collapse toward their pretrained label-vocabulary prior in opposite directions

**Stack:** PyTorch · Unsloth · Ray · MLflow · ClickHouse · Prometheus/Grafana

---

## Also

**ML StatArb** — a systematic market-neutral equity platform over a 12,000-ticker universe, combining deep neural networks with nearest-neighbor retrieval over learned embeddings across 25 years of minute-resolution market data. Not open source; write-up at [tesseractanalytics.ai/statarb.html](https://tesseractanalytics.ai/statarb.html).

---

## Tools I reach for

`Python` `SQL` `PyTorch` `DuckDB` `ClickHouse` `Snowflake` `dbt` `Ray` `MLflow` `Docker` `AWS` `Linux`

---

📫 [LinkedIn](https://www.linkedin.com/in/alexdolotov/) · [tesseractanalytics.ai](https://tesseractanalytics.ai)
