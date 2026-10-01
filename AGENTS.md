# 🤖 Agent Operational Rules & Workflow Protocol

> **Project**: Marketplace RAG Intelligence (`rag-marketplace`)  
> **Environment**: Windows / Python 3.10+ / DuckDB / ChromaDB / Gemini API

---

## ⚡ 1. Pre-Flight Protocol (Wajib Sebelum Menulis Kode)
1. **Baca Konteks Hidup**: Selalu baca [SYSTEM_STATE.md](file:///d:/porto/rag-marketplace/SYSTEM_STATE.md) dan [docs/architecture.md](file:///d:/porto/rag-marketplace/docs/architecture.md) sebelum memulai pekerjaan arsitektur/fitur baru.
2. **Patuhi Data Contract**: Jangan mengubah struktur input/output fungsi utama tanpa memperbarui spesifikasi di `docs/architecture.md`.
3. **Komponen Mapping**: Rujuk tabel *Component & Code Map* di dokumen arsitektur untuk langsung menuju file target.

---

## 🎯 2. Adaptive Rigor (Tingkat Ketelitian Berdasarkan Tugas)

- **Level 1 (Micro Fix / UI tweak / Typo)**:
  - Eksekusi langsung ke file target tanpa formalitas panjang.
- **Level 2 (Fitur Sedang / Penambahan Query)**:
  - Rencana singkat ➔ Tulis kode modular ➔ Jalankan uji coba ➔ Sync `SYSTEM_STATE.md`.
- **Level 3 (Perubahan Arsitektur / Refactor Inti Engine)**:
  - Wajib jalankan siklus penuh: `/plan` ➔ Chunking implementasi ➔ `/test` (`python evaluate.py`) ➔ Update `docs/architecture.md` & `SYSTEM_STATE.md`.

---

## 🔍 3. Root Cause Analysis (RCA) Protocol untuk Debugging
Jika terjadi error runtime atau kegagalan query:
1. **Dilarang langsung menebak tanpa data.**
2. Agen wajib menyajikan analisa 3 poin:
   - **Root Cause**: Mengapa error terjadi di runtime (misal: data type mismatch, API quota, schema drift).
   - **Asumsi Kode Lama**: Kenapa logic sebelumnya gagal mengantisipasi kasus ini.
   - **Solusi & Pencegahan Regresi**: Kode perbaikan dan cara mengujinya agar tidak terulang.

---

## 🧪 4. Verification & Green-Light Gate
Sebelum menandai task selesai `[x]` di `SYSTEM_STATE.md`:
- Jalankan verifikasi evaluasi:
  ```powershell
  python evaluate.py
  ```
- Pastikan semua test case (Deterministic SQL + Qualitative RAG) menghasilkan status **PASSED (100%)**.

---

## 🔄 5. State & Knowledge Sync (`/sync-docs`)
Setiap kali menyelesaikan fitur atau sesi kerja:
1. Perbarui checklist dan catatan lingkungan di `SYSTEM_STATE.md`.
2. Jika ada solusi bug unik / pola arsitektur penting, tawarkan untuk dicatat ke Obsidian Vault.
