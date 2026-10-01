# 🏗️ System Architecture & Data Flow

## 1. System Overview Diagram

```mermaid
flowchart TD
    User([User / Decision Maker]) --> UI[Gradio Interface app.py]
    UI --> Router[Intent Router src/rag_engine.py]
    
    subgraph Analytics Path [Deterministik / Angka]
        Router -->|Tabular / Metrics Query| Text2SQL[Text-to-SQL Engine]
        Text2SQL -->|Exec SQL| DuckDB[(DuckDB OLAP Engine)]
        DuckDB -->|Raw SQL Results| Synthesizer[LLM Synthesizer]
    end
    
    subgraph Qualitative Path [Kualitatif / Sentiment]
        Router -->|Ulasan / Komplain Query| VectorSearch[ChromaDB Hybrid Search]
        VectorSearch -->|Relevant Reviews| Synthesizer
    end
    
    Synthesizer --> UI
```

---

## 2. Component & Code Map (Navigasi Instan untuk AI & Developer)

| Komponen di Diagram | File Path Utama | Tanggung Jawab / Entry Point |
| :--- | :--- | :--- |
| **Gradio UI** | [`app.py`](file:///d:/porto/rag-marketplace/app.py) | Antarmuka interaktif, layout visual, dan visualisasi chart. |
| **Intent Router** | [`src/rag_engine.py`](file:///d:/porto/rag-marketplace/src/rag_engine.py) | Klasifikasi prompt: `analytics`, `qualitative`, atau `hybrid`. |
| **Text-to-SQL Engine** | [`src/rag_engine.py`](file:///d:/porto/rag-marketplace/src/rag_engine.py) | Generate DuckDB SQL query deterministik dari input user. |
| **DuckDB Storage** | [`src/database.py`](file:///d:/porto/rag-marketplace/src/database.py) | Eksekusi query OLAP lokal berkecepatan tinggi (`data/marketplace.duckdb`). |
| **ChromaDB Store** | [`src/database.py`](file:///d:/porto/rag-marketplace/src/database.py) | Vector store & semantic similarity search untuk ulasan produk. |
| **Data Ingestion** | [`src/data_pipeline.py`](file:///d:/porto/rag-marketplace/src/data_pipeline.py) | Cleaning dataset CSV, embedding generation, dan database population. |
| **Automated QA** | [`evaluate.py`](file:///d:/porto/rag-marketplace/evaluate.py) | Suite pengujian otomatis untuk validasi Text2SQL dan RAG similarity. |

---

## 3. Key Data Contracts (Kontrak Data Antar-Komponen)

```python
# 1. Router Classification Contract
RouterOutput = {
    "intent": "analytics" | "qualitative" | "hybrid",
    "reasoning": str,
    "confidence": float
}

# 2. Analytics / Text2SQL Result Contract
SQLResult = {
    "generated_sql": str,
    "columns": list[str],
    "rows": list[tuple],
    "row_count": int,
    "execution_time_ms": float
}

# 3. Qualitative / Vector Search Contract
VectorResult = {
    "reviews": list[dict], # [{"review_text": str, "rating": int, "sentiment": str, "distance": float}]
    "total_found": int
}
```

---

## 4. Known Failure Modes & Fallback Strategy

| Skenario Kegagalan | Kemungkinan Penyebab | Strategi Fallback / Self-Healing |
| :--- | :--- | :--- |
| **DuckDB Syntax Error** | AI meng-generate dialek Postgres/MySQL yang tidak didukung DuckDB. | Catch exception ➔ Feed error back ke LLM untuk re-prompt 1x auto-correction. |
| **Zero Vector Matches** | Keyword pencarian terlalu spesifik / filter out-of-range. | Fallback ke semantic search tanpa metadata filter + notifikasi ramah pengguna. |
| **Gemini API Rate Limit / Timeout** | Kuota API tercapai atau latency jaringan. | Fallback ke cached responses atau pesan peringatan timeout terstruktur. |

---

## 5. Architectural Rationale
1. **Mengapa DuckDB?** DuckDB adalah OLAP in-process database yang memproses jutaan baris data agregasi (`SUM`, `AVG`, `GROUP BY`) dalam hitungan milidetik secara lokal tanpa overhead server DB.
2. **Mengapa Text-to-SQL + Metrics Layer?** RAG berbasis vector embedding biasa **pasti halusinasi** saat ditanya total nilai penjualan. Text-to-SQL memastikan perhitungan matematika 100% tepat.
3. **Mengapa ChromaDB?** Ringan, file-based, gratis, dan mendukung vector similarity search untuk ulasan pelanggan secara lokal.
