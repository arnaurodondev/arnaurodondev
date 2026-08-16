# Arnau Rodon Comas

Machine learning engineer building **ML systems, AI infrastructure and agentic knowledge systems**.

I work across data and knowledge pipelines, retrieval, training/inference infrastructure, evaluation, observability, and the software required to make ML systems reliable in operation.

Based in Barcelona. BSc Mathematical Engineering in Data Science, Universitat Pompeu Fabra — **GPA 8.88/10, ranked 4th of 48**.

---

## Currently

**Data Solutions Engineer, Forward-Deployed @ MeshX** · March 2025 – present

Embedded with a major international airport group, working across finance, cargo and operations on production data and machine-learning systems.

* Built shared ML training/inference infrastructure using Spark application workloads, MLflow/S3 and typed Python abstractions reused across three production systems.
* Led a production TensorFlow forecasting system with 7 multi-output, multi-horizon LSTMs for cargo tonnage, ULD requirements, revenue and resource demand; best sub-model achieved **3.6% SMAPE**.
* Built Spark/SQL pipelines across 30+ business workflows producing ~100 reusable production data products.
* Designed deterministic entity reconciliation across five heterogeneous operational systems for auditable flight-level cost attribution and scenario analysis.

---

## Worldview

**[Worldview](https://github.com/arnaurodondev/worldview)** is an open-source 11-service event-driven AI platform for reasoning over heterogeneous, continuously changing financial information.

<p align="center">
  <img src="assets/worldview-architecture.png" alt="Worldview system architecture" width="850">
</p>

Its core design preserves four evidence modalities in their native representations rather than flattening everything into a single retrieval index:

* **Measured state** — prices, fundamentals and time series
* **Reported assertions** — news and regulatory filings
* **Collective expectations** — prediction-market probabilities
* **Private state** — portfolio positions and watchlists

They share canonical entities, topics and time, allowing the agent to move between different forms of evidence while preserving provenance end to end.

### Knowledge construction

Continuous ingestion pipeline:

`deduplication → relevance routing → NER → entity resolution → relation extraction → knowledge graph`

GLiNER identifies 11 financial entity classes and a five-stage resolution cascade maps mentions to canonical entities.

Relations are materialized into an Apache AGE knowledge graph with:

* source-passage provenance
* temporal validity
* six semantic decay classes
* confidence scores
* contradiction edges rather than destructive overwrites

Each graph edge links bidirectionally to the passage that produced it, so graph traversal remains directly traceable to source evidence.

### Retrieval and agent layer

The agent reasons across four retrieval modalities:

* **Hybrid text retrieval** — HNSW + BM25 + reciprocal-rank fusion
* **Temporal graph traversal** — multi-hop openCypher queries
* **Exact structured lookup** — prices, fundamentals and time series
* **State tools** — prediction markets and portfolio state

Because the stores share canonical identifiers, the output of one tool can parameterize another.

A retrieved passage can identify an entity → seed a graph traversal → discover another company → trigger an exact fundamentals lookup → scope a new passage search.

Each step can change the type of evidence being queried while preserving provenance across the full chain. The agent is therefore not simply reformulating queries against one index: it can move between different retrieval semantics as the reasoning process evolves.

### Grounding and evaluation

The system uses a **typed evidence contract** rather than treating all tool outputs as equivalent.

Citation provenance, phantom-source detection, numeric grounding, required-tool coverage and other deterministic checks execute before the LLM judge, so structurally invalid answers fail regardless of fluency.

Across **284 benchmark questions executed three times**, **251 received a non-failing majority-vote verdict**, including **205 rated strong**. A 50-item manually labelled calibration set reached **κ = 0.86** agreement with the evaluation pipeline.

On 24 cross-modal questions, restricting the agent to text retrieval alone reduced mean evaluation score from **94.8 → 46.4**, showing the system's dependence on graph traversal, structured-data lookup and state tools rather than text retrieval alone.

A learned relevance-routing model also controls expensive relation extraction:

* ROC-AUC: **0.639 → 0.828**
* ~**25% fewer extraction calls**
* ~**94% of yield-positive documents retained**

The project is my BSc thesis and the basis of ongoing research on continuous knowledge construction, grounded agentic systems and cross-modal tool reasoning.

---

## Research

### Market-State Momentum

**[Winners & Losers in Motion: A Market-State Signal that Reverses Roles for Robust Returns (1940–2024)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5130289)**

Empirical asset-pricing research across **84 years of US equity data and ~40M CRSP daily records**, with a fully reproducible ingestion-to-inference pipeline.

Presented at the **World Finance & Banking Symposium, Brno 2025**.

### The Weathervane Strategy

Config-driven Python research engine over **~25M historical financial records**, supporting ~3,500 walk-forward out-of-sample experiments, bias-safe signal caching and auditable trade-level outputs.

**Top-5 finalist at the Southeastern Hedge Fund Competition 2026** — the only solo participant among 44 teams from 33 universities.

Walk-forward backtest: **19.38% CAGR · 0.97 Sharpe · −24.56% max drawdown** over 2005–2025, net of per-stock transaction costs.

*Backtest/research only; never traded live.*

---

## Stack

**Languages**
Python · SQL · TypeScript

**ML / AI**
PyTorch · TensorFlow · scikit-learn · GLiNER · RAG · Knowledge Graphs · Agentic Systems · ML Evaluation

**Systems & Data**
Apache Spark · Kafka/Avro · PostgreSQL · TimescaleDB · pgvector · Apache AGE · Kubernetes

**Backend & Infrastructure**
FastAPI · Docker · S3/MinIO · MLflow · Prometheus · Grafana · OpenTelemetry · Linux

---

[LinkedIn](https://linkedin.com/in/arnau-rodon) · [arnaurodondev@gmail.com](mailto:arnaurodondev@gmail.com)
