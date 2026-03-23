<div align="center">

# Arnau Rodon Comas

**Research & ML Engineer · Mathematical Engineering in Data Science**

Barcelona · [rodonarnau@gmail.com](mailto:rodonarnau@gmail.com) · [linkedin.com/in/arnau-rodon](https://linkedin.com/in/arnau-rodon) · [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5130289)

</div>

---

I build systems where the interesting problems live at the boundary between mathematics and engineering — where the design decision isn't which library to call, but what the model should represent, how uncertainty should propagate, and whether the abstraction you chose will hold under real data.

Currently finishing a BSc in Mathematical Engineering in Data Science at **Universitat Pompeu Fabra** (GPA 8.84/10), with a First-class exchange year at the University of Essex. Forward-deployed at **MeshX** building production ML and data systems for a major international airport group in the Middle East.

---

## What I'm building

**[Worldview](https://github.com/arnaurodondev/worldview)** — *Final-year thesis, Sep 2025–present*

A financial intelligence platform that asks: how do you fuse unstructured document streams, structured time-series, and symbolic knowledge into LLM-grounded reasoning that degrades gracefully under conflicting or stale information?

The system is a 10-service event-driven architecture built around three interconnected problems. First, entity resolution across noisy financial text — a 4-step cascade handling name variation, abbreviation, and ambiguity at scale. Second, knowledge graph semantics — distinguishing persistent relational facts from time-bounded, source-attributed claims, with per-decay-class confidence recomputation and contradiction detection. Third, hybrid retrieval — fusing dense ANN search at multiple granularities, graph neighbourhood traversal, structured time-series queries, and relation-summary retrieval via cross-encoder reranking into a grounded context window.

`Python` `FastAPI` `Apache Kafka` `PostgreSQL` `pgvector` `Apache AGE` `TimescaleDB` `GLiNER` `HuggingFace` `Docker` `Kubernetes`

---

## Research

**[Winners & Losers in Motion](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5130289)** — *SSRN working paper, 2024*

Conditional momentum across 84 years of US equity data (~40M daily CRSP records). Implements a binary market-regime classifier, Newey-West HAC-corrected decile return attribution, subperiod robustness checks, and bootstrapped confidence intervals. Presented at the **World Finance & Banking Symposium**, Brno (2025).

**[The Weathervane Strategy](https://github.com/arnaurodondev/weathervane-strategy)** — *Personal research, Sep 2024–Mar 2025*

A 14k-line, config-driven Python backtesting system implementing adaptive market-regime momentum: Cooper regime detection, Jegadeesh–Titman overlapping cohorts, Fama-French 12-sector signal neutralisation, and stock-level transaction cost modelling (Corwin-Schultz, Amihud, short-borrow schedules). Exhaustive (J, K, L, G) grid search with walk-forward validation. Optimal configuration: ~21.75% CAGR, 1.01 Sharpe (2005–2025, net of costs).

**[Market-State Cross-Sectional Momentum](https://github.com/arnaurodondev/market-state-cross-sectional-momentum)** — *Personal research, Oct 2024–Feb 2025*

End-to-end empirical research pipeline underlying the SSRN paper. Full ingestion, signal construction, overlapping portfolio P&L aggregation, and automated statistical reporting over the CRSP universe.

---

## Production work

At **MeshX** (Feb 2025–present), forward-deployed on an AI Sprint for a major airport group — delivering 5 production-grade AI/data use cases across ground handling, cargo, and finance:

- LSTM-based cargo forecasting: multi-output, multi-horizon prediction under high inter-series correlation and irregular operational shocks
- Activity-based cost attribution across ~30 business processes: deterministic allocation across heterogeneous sources with partial and conflicting identifiers
- ~100 reusable, schema-enforced data products integrating SAP, Avtura, Inform, Proveo, Hermes, and HR systems
- ML library design and maintenance for the meshX Foundation platform

---

## Stack

```
ML & AI        PyTorch · TensorFlow · HuggingFace/transformers · GLiNER · scikit-learn
               LSTM · RAG · vector search · knowledge graphs · statistical hypothesis testing

Data           Apache Spark · PySpark · Apache Kafka + Avro · PostgreSQL (TimescaleDB · pgvector · AGE)
               AWS · Docker · Kubernetes

Research       Python (NumPy · pandas · SciPy · statsmodels) · SQL
               Backtesting · HAC/Newey-West · bootstrap methods · walk-forward validation

Architecture   Hexagonal / Clean · event-driven microservices · transactional outbox
               Type-annotated Python · unit & integration testing · reproducible pipelines
```

---

## Interests

Quantitative finance and systematic strategies · knowledge representation and reasoning under uncertainty · large-scale empirical research · distributed systems design · the gap between what a model learns and what it knows

---

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=arnaurodondev&show_icons=true&hide_border=true&title_color=1a1a2e&icon_color=1a1a2e&text_color=333333&bg_color=ffffff&hide=stars)
&nbsp;&nbsp;
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=arnaurodondev&layout=compact&hide_border=true&title_color=1a1a2e&text_color=333333&bg_color=ffffff&langs_count=6)

</div>
