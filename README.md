# KantorBrain — Graph-Backed Company Memory for AI Agents

A starter prototype built for the **Graph Hacks: Context for AI Agents** hackathon (WeMakeDevs × FalkorDB, October 2026).

## Problem & Core Idea

When multiple specialized AI agents collaborate on real projects, decisions get superseded, tasks change owners, and audit receipts accumulate across disconnected logs. Plain vector similarity search struggles with **multi-hop path questions** such as *"Which decision about X is still active, and what superseded the earlier one?"* or *"Which auditor approved task T1?"*

**KantorBrain** models agent runlogs and handoffs directly as a **FalkorDB property graph** so agents and humans retrieve answers by traversing explicit Cypher paths — every answer is tied to a source node ID rather than guessed from embeddings.

## Implemented Graph Schema (`src/graph.py` & `src/ingest.py`)

```text
(:Employee)-[:MEMUTUSKAN]->(:Decision)
(:Decision)-[:DIGANTIKAN_OLEH]->(:Decision)
(:Employee)-[:MENGERJAKAN]->(:Task)
(:Employee)-[:MEMBUAT]->(:Receipt)-[:MENYETUJUI]->(:Task)
```

JSONL runlog event format (`data/sample_runlog.jsonl`):

```json
{"kind": "decision", "id": "D1", "text": "...", "by": "chief-of-staff", "replaces": null}
{"kind": "task", "id": "T1", "title": "...", "owner": "frontend-dev"}
{"kind": "receipt", "id": "R1", "task": "T1", "verdict": "APPROVED", "by": "quality-auditor"}
```

## Prerequisites

- **Docker** (for local FalkorDB) or a FalkorDB Cloud instance
- **Python 3.10+**

## Running Locally

```bash
git clone https://github.com/AHMADYAZIDALFARISI/graph-hacks-kantor-brain.git
cd graph-hacks-kantor-brain

docker compose up -d          # Starts FalkorDB on localhost:6379
pip install -r requirements.txt
cp .env.example .env          # Defaults work locally; LLM_API_KEY is optional
python -m src.demo            # Seeds sample_runlog.jsonl and runs 3 demo graph queries
```

Ingest your own JSONL runlogs and query the graph directly:

```bash
python -m src.ingest --runlog-dir data
python -m src.agent "keputusan apa soal landing page yang masih berlaku?"
python -m src.agent "jejak D1"
```

Run the connection smoke test (requires FalkorDB running):

```bash
python -m unittest discover -s tests -v
```

## Project Structure

```text
graph-hacks-kantor-brain/
├── docker-compose.yml       # Local FalkorDB container (port 6379)
├── requirements.txt         # falkordb Python client
├── .env.example             # Configuration template (no real secrets)
├── PROPOSAL.md              # Hackathon concept proposal
├── data/sample_runlog.jsonl # Sample decision, task, and receipt events
├── src/
│   ├── config.py            # Environment variable configuration
│   ├── graph.py             # FalkorDB connection & index setup
│   ├── ingest.py            # JSONL event -> Cypher MERGE ingestion
│   ├── agent.py             # Keyword-routed Cypher query interface
│   └── demo.py              # End-to-end seed + query demonstration
└── tests/
    └── test_graph_smoke.py  # FalkorDB connectivity smoke test
```

## Status & Known Limitations

- **Hackathon starter prototype:** Not a production knowledge-graph platform.
- **Keyword-based query router:** `src/agent.py` currently routes questions using deterministic Indonesian keyword matching (`keputusan`, `kedaluwarsa`, `jejak`, `siapa`) directly to Cypher queries rather than free-form NL-to-Cypher generation.
- **No LLM required:** Answers are returned directly from FalkorDB Cypher query results with traceable node IDs (`LLM_API_KEY` is optional and unused by the deterministic fallback path).
- **Sample data:** The demo runs against `data/sample_runlog.jsonl`; real-world usefulness depends on complete structured runlogs.

---

### Ringkasan (Bahasa Indonesia)

Prototipe awal **KantorBrain** untuk hackathon *Graph Hacks: Context for AI Agents* (WeMakeDevs × FalkorDB). Memetakan keputusan (`Decision`), penggantian keputusan (`DIGANTIKAN_OLEH`), tugas (`Task`), dan bukti audit (`Receipt`) agen AI ke dalam graf FalkorDB agar pertanyaan multi-hop dapat dijawab langsung lewat query Cypher dengan sumber ID yang dapat ditelusuri.
