<div align="center">

# 🦋 Retrieval Pipeline

### Three-tier evidence retrieval · built for **PS-18 / ADITI 4.0 — Sovereign OSINT**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/vector-pgvector%20%2B%20HNSW-0f9d58?style=flat-square)
![bge-m3](https://img.shields.io/badge/embedder-bge--m3-ff6f00?style=flat-square)
![AGE](https://img.shields.io/badge/graph-Apache%20AGE-8b5cf6?style=flat-square)
![License](https://img.shields.io/badge/license-internal%20use%20%2B%20credit-grey?style=flat-square)

**Lexical → Dense → Graph** · one Postgres · three independently upgradeable tiers

*Extracted & adapted from [Prathamkumar-1/Payflow_2.0](https://github.com/Prathamkumar-1/Payflow_2.0) — only the retrieval spine, nothing else.*

</div>

---

## 🦋 The butterfly — whole structure at a glance

```
                        🌐  OSINT STREAMS
              news RSS/HTML          social (X, Reddit, Telegram)
                        ╲                  ╱
                         ╲                ╱
                          ▼              ▼
                        ┌─────────────────────┐
                        │   UEO  →  Kafka     │   ingest spine
                        └─────────────────────┘
                                  │
                                  ▼
                    ╔═══════════════════════════╗
        ┌───────────╢   🐘  P O S T G R E S    ╟───────────┐
        │           ╚═══════════════════════════╝           │
        │            evidence + claim + source tables        │
        ▼                    ▼                      ▼        
 ┌─────────────┐    ┌──────────────┐      ┌──────────────┐
 │  TIER 1     │    │   TIER 2     │      │   TIER 3     │   ◀── wings
 │  🔤 lexical │    │  🧲 dense     │      │  🕸  graph    │
 │  tsvector   │    │  bge-m3      │      │  Apache AGE  │
 │  retriever  │    │  → pgvector  │      │  Cypher      │
 └──────┬──────┘    └──────┬───────┘      └──────┬───────┘
        └──────────┬───────┴──────────────┬──────┘
                   ▼      merged          ▼
            ┌────────────────────┐   ┌──────────────────┐
            │  context assembly  │   │ credibility      │
            └────┬─────────┬─────┘   │ engine (graph)  │
                 ▼         ▼         └──────────────────┘
          🧠 Nemotron   ⚙️ Gemma
           reasoning    tool calls
```

*One body (Postgres), two wings (retrieval tiers + graph scoring), one spine (UEO → Kafka). Each tier upgrades independently — run Tier 1 today, light Tier 2/3 whenever.*

---

## ⚡ The three tiers

### 🔤 Tier 1 — Lexical · [`chat/retriever.py`](src/adaptive_kg/chat/retriever.py)

```mermaid
flowchart LR
    Q[query] --> R["tsvector match<br/>over card_* tables"] --> RK["ranked Cards<br/>(label, text, rank)"]
    style R fill:#4169E1,color:#fff
```

- Postgres full-text — **zero models, zero GPU, works the moment tables exist**
- `chat/router.py` fans out across every registered DB — *one broken DB never takes the chat down*

### 🧲 Tier 2 — Dense / Hybrid · [`generate/embed.py`](src/adaptive_kg/generate/embed.py)

```mermaid
flowchart LR
    C[card text] --> E["bge-m3<br/>(Ollama)"] --> V["pgvector column<br/>+ HNSW index"]
    style E fill:#ff6f00,color:#fff
    style V fill:#0f9d58,color:#fff
```

- **Same embedder the PS-18 plan already chose** — drop-in
- Idempotent & resumable (only embeds `embedding IS NULL` rows)
- 🩹 **War story included:** the bge-m3 *NaN-embedding batch crash* is already fixed here (mask-substitution + per-item fallback) — a bug we would have hit ourselves

### 🕸 Tier 3 — Graph · [`age_sync.py`](src/adaptive_kg/age_sync.py)

```mermaid
flowchart LR
    T["entity_* / edge_*<br/>tables"] --> S["bulk INSERT<br/>ag_catalog"] --> G["AGE graph<br/>(Cypher)"]
    style G fill:#8b5cf6,color:#fff
```

- Apache AGE = **Cypher inside the Postgres we already run** (next to PostGIS)
- Bulk-insert pattern proven at **36M+ entities / 13M+ edges** scale
- 🥊 *Decision note:* competes with **FalkorDB** for the "one fewer service" slot — benchmark both before v2

---

## 🗺️ Where it lands in PS-18

```mermaid
flowchart TB
    SC["🕸 scrapers<br/>news + social"] --> UEO["🧾 UEO<br/>universal evidence object"]
    UEO --> K["📨 Kafka raw.ueo"]
    K --> PG[("🐘 Postgres")]
    PG --> T1["🔤 Tier 1 lexical"]
    PG --> T2["🧲 Tier 2 dense"]
    PG --> T3["🕸 Tier 3 AGE graph"]
    T1 --> CTX["📦 context assembly"]
    T2 --> CTX
    T3 --> CTX
    T3 -.-> CE["⚖️ credibility engine<br/>(scores on graph nodes)"]
    CTX --> N["🧠 Nemotron · reasoning"]
    CTX --> G["⚙️ Gemma · tool calls"]
    style PG fill:#4169E1,color:#fff
    style CE fill:#b91c1c,color:#fff
```

| This repo's module | Becomes, in PS-18 |
|---|---|
| `chat/retriever.py` | evidence lookup over **UEO-derived Claim/Entity cards** |
| `chat/router.py` | fan-out across the **6 subgraphs** |
| `generate/embed.py` | **UEO/claim embeddings** — unchanged embedder |
| `age_sync.py` | Claim/Entity/Source tables → **AGE graph** for multi-hop traversals |

---

## 📁 What's inside

```
src/adaptive_kg/
├── chat/
│   ├── retriever.py      🔤  Tier 1 — lexical retrieval (tsvector)
│   └── router.py         🔀  fan-out across registered DBs, failure-isolated
├── generate/
│   └── embed.py          🧲  Tier 2 — bge-m3 → pgvector, resumable, NaN-proof
├── age_sync.py           🕸  Tier 3 — tables → Apache AGE graph, bulk scale
└── config · registry · freshness   ⚙️  light shared deps (settings, DSN helpers)
```

## 🚫 Left behind on purpose

| Excluded | Why |
|---|---|
| `akg register / snapshot` (DB ingestion) | ingests SQL databases — our streams are news/social, not DBs |
| 7-pass ontology generation | our ontology is the fixed **6-subgraph PS-18 model** |
| `kgbot` chatbot server | our agents are CrewAI, already chosen |
| PII tiering | revisit for analyst access tiers — not prototype-critical |

---

## ⚙️ Quickstart

```bash
pip install -r requirements.txt
# Postgres — we point it at the PS-18 instance that already runs PostGIS
# Tier 2: Ollama serving bge-m3  (AKG_EMBEDDINGS_URL / AKG_EMBEDDINGS_MODEL)
```

```python
from adaptive_kg.chat.router import fanout_retrieve   # Tier 1
from adaptive_kg.generate import embed                 # Tier 2
from adaptive_kg.age_sync import ...                   # Tier 3
```

## 📜 Provenance & license ⚠️

- **Source:** [Prathamkumar-1/Payflow_2.0](https://github.com/Prathamkumar-1/Payflow_2.0) — modules copied verbatim, `adaptive_kg.*` import paths intact
- Source repo **carried no LICENSE** at extraction → **internal reference/adaptation use, credit preserved, do not redistribute.** If this ships, get the author's license decision first (or clean-room the adapted parts).

---

<div align="center">

**🦋 one line:** *lexical → dense → graph — three upgradeable retrieval tiers inside the Postgres we already run, with the bge-m3 robustness fixes pre-solved.*

</div>
