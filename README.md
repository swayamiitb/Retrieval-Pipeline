# Retrieval Pipeline — Extracted for PS-18 / ADITI 4.0

> **What this is:** the retrieval-side components extracted from
> [Prathamkumar-1/Payflow_2.0](https://github.com/Prathamkumar-1/Payflow_2.0)
> (the `adaptive-kg` pipeline), kept here as our reference + adaptation base.
> Only the parts relevant to **PS-18 Sovereign OSINT** were taken — nothing else.

---

## 1. Why we took only the retrieval part

The source project is a **database → knowledge-graph → chatbot** pipeline (BI use case).
Its *ingestion* ingests SQL databases — **not applicable** to us (our ingestion is
news/social scraping → UEO → Kafka, per the 30-day build plan).

Its **retrieval architecture** is directly relevant, well-engineered, and uses the
**same components our stack already chose**. That's what this folder contains.

## 2. The three retrieval tiers (why this design is good for us)

```
Tier 1  Lexical      Postgres tsvector full-text over card tables
                     → works instantly, no model, zero GPU
Tier 2  Dense/Hybrid bge-m3 embeddings → pgvector column + HNSW index
                     → semantic recall (SAME embedder as our PS-18 plan)
Tier 3  Graph        Apache AGE (Cypher inside Postgres) — multi-hop queries
                     → our "claim → source → event" traversal pattern
```

Tiers upgrade **independently** — you can run Tier 1 today and add Tier 2/3 without
touching the query interface. That maps exactly onto our prototype → v2 scaling.

**Tier 3 decision note:** AGE = graph **inside the Postgres we already run**
(PostGIS). It competes with FalkorDB for the "one fewer service" slot — benchmark
both (see `CREDIBILITY_ENGINE_SPEC` backlog / benchmark plan).

## 3. What's in here (file map)

| File (this repo) | Original location | What it does | PS-18 adaptation |
|---|---|---|---|
| `src/adaptive_kg/chat/retriever.py` | `chat/retriever.py` | Tier-1 lexical retrieval over `card_*` tables | Point at **UEO-derived Claim/Entity cards** instead of BI cards |
| `src/adaptive_kg/chat/router.py` | `chat/router.py` | Fan-out retrieval across multiple registered DBs; one broken DB never kills the chat | Fan-out across our **6 subgraphs / sources** |
| `src/adaptive_kg/generate/embed.py` | `generate/embed.py` | **bge-m3 → pgvector**, idempotent/resumable, with the **NaN-embedding batch-crash fix** | Use as-is for **UEO/claim embeddings** — we planned bge-m3 anyway; the NaN fix is a war story we'd have hit ourselves |
| `src/adaptive_kg/age_sync.py` | `age_sync.py` | Postgres tables → **Apache AGE graph**, bulk insert at 36M+ row scale | Sync our Claim/Entity/Source tables → AGE graph for Tier-3 traversals |
| `src/adaptive_kg/config.py`, `registry/`, `freshness.py` | — | Light shared deps (settings, DB registry, DSN helpers) | Keep — small and clean |

## 4. What we deliberately did NOT take

- ❌ The DB ingestion/snapshot layer (`akg register/snapshot`) — wrong input domain for OSINT
- ❌ The ontology-generation passes + chatbot server (`kgbot/`) — our ontology is the
  fixed 6-subgraph PS-18 model; our agents are CrewAI, already chosen
- ❌ PII masking tiers — revisit later for analyst access tiers, not prototype-critical

## 5. Provenance & license ⚠️

- **Source:** https://github.com/Prathamkumar-1/Payflow_2.0 — extracted verbatim,
  imports intact (`adaptive_kg.*` paths preserved so the modules run unchanged).
- The source repo **carried no LICENSE file** at extraction time. Until that's
  clarified: **internal reference/adaptation use, credit preserved, do not
  redistribute.** If this becomes a shipped component, get the author's license
  decision first (or rewrite the adapted parts clean-room).

## 6. Run requirements

```
pip install -r requirements.txt
# Postgres (any instance; we will point it at the PS-18 Postgres that runs PostGIS)
# Ollama serving bge-m3 for Tier 2:  AKG_EMBEDDINGS_URL / AKG_EMBEDDINGS_MODEL
```

Entry points (see docstrings in each file):

```python
from adaptive_kg.chat.router import fanout_retrieve      # Tier 1 across DBs
from adaptive_kg.generate.embed import ...               # Tier 2 embedding build
from adaptive_kg.age_sync import ...                     # Tier 3 graph sync
```

## 7. How this fits the PS-18 stack

```
scrapers → UEO → Kafka → Postgres (evidence + claim cards)
                                   ├─ Tier 1: tsvector lookup          (retriever.py)
                                   ├─ Tier 2: bge-m3 → pgvector        (embed.py)
                                   └─ Tier 3: AGE graph traversal      (age_sync.py)
                                   ▼
                    context assembly → Nemotron (reasoning) / Gemma (tool calls)
                                   ▼
                    credibility engine scores claims on the graph nodes
```

**One line for the group:**
> *Retrieval reference extracted from Payflow_2.0: three upgradeable tiers
> (lexical → bge-m3/pgvector → AGE graph) that slot onto our existing Postgres,
> with the bge-m3 robustness fixes already solved. Ingestion and chatbot parts
> intentionally excluded — not our use case.*
