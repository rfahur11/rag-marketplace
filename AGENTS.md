# Rag Marketplace — Project Rules

- **Stack**: Python 3.10+, DuckDB, ChromaDB, Pandas, Pandera, Gradio, `google-genai`, Pytest.
- **Commands**: `.\.venv\Scripts\activate && python app.py` | `python evaluate.py` | `pytest`.
- **Invariants**:
  - Read `SYSTEM_STATE.md` and `docs/architecture.md` before changing hybrid SQL/vector routing or schemas.
  - Keep deterministic financial aggregations in DuckDB SQL (never delegate arithmetic to vector RAG); update `docs/architecture.md` whenever core data contracts change.
  - Run `python evaluate.py` (100% pass across Deterministic SQL + Qualitative RAG) before marking evaluation tasks done.

## Skill Auto-Routing
| Skill | Trigger Keywords | Path |
| :--- | :--- | :--- |
| *(none local)* | — | — |

> Update this Skill Auto-Routing table whenever adding or modifying a skill in `.agents/skills/`.
