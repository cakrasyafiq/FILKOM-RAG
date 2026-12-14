# Product Requirements Document (PRD): FILKOM UB Academic Rules RAG Assistant

**Version:** 1.0 (Prototype)  
**Date:** December 14, 2026  
**Target Budget:** \$0 / month (100% Free Tier)  
**Target Users:** FILKOM UB students (Regular & International/IUP)

---

## 1. Executive Summary & Goal

FILKOM UB students frequently struggle to find accurate answers inside lengthy, dense academic regulations (*Pedoman Pendidikan*, *SOP Skripsi/PKL*, *SK Dekan*, etc.). Searching manually through multiple ~100-page PDFs containing tables and flowcharts is slow and error-prone.

**Goal:** Build and deploy a **100% free, strictly grounded, bilingual (Indonesian/English) RAG web application** that answers student questions about FILKOM UB academic laws and regulations—backed by clickable source citations—while refusing to guess when information is not in the indexed documents.

---

## 2. Scope

### In-Scope (v1 Prototype)
- **Corpus:** 6–10 latest official FILKOM UB regulatory PDFs (~100 pages each; ~600–1,000 pages total), including complex tables and embedded diagrams/images.
- **Ingestion Pipeline:** Standalone Python notebook/script designed to run on **Google Colab (Free T4 GPU)** to parse dirty PDFs, chunk with structural metadata, embed, and upsert into Pinecone.
- **Web Application:** Stateless, multi-turn chat web app built with **Next.js (TypeScript)** and deployed on **Vercel (Free Hobby Tier)**.
- **Bilingual Support:** Responds in Indonesian or English, matching the student's query language (even when source documents are primarily in Indonesian).
- **Strict Grounding & Clickable Citations:** Every factual claim must cite `[Document Title, Hal. X]` with a clickable link opening the source PDF at the referenced page (`#page=X`). Explicit refusal when the answer is not found.
- **Quota Handling:** Graceful UI notification/popup when Google AI Studio free-tier rate or daily limits are reached.
- **Verification:** A 25–35 question golden evaluation set to verify accuracy, citation correctness, and zero-hallucination refusals before sharing.

### Non-Goals (Out of Scope for v1)
- User authentication / `@student.ub.ac.id` login.
- Server-side database or persistent cross-device chat history.
- Web-based Admin UI for uploading or managing PDFs.
- Personalized academic queries (e.g., checking a student's SIAM, KHS, NIM, or personal GPA).
- Automated web scraping of FILKOM UB portals.
- Multi-cohort (*angkatan*) rule diffing beyond indexing the latest official documents.

---

## 3. System Architecture & Free-Tier Stack

Because heavy PDF parsing runs asynchronously in Google Colab, the live web app only performs lightweight API calls and requires **no Python runtime in production**.

```mermaid
flowchart LR
    subgraph Offline["1. Offline Ingestion (Google Colab - Free T4 GPU)"]
        PDF["FILKOM UB PDFs\n(6-10 docs, ~100p each)"] --> Parse["GPU PDF Parser\n(Docling / Marker)\n+ Gemini Flash for Diagrams"]
        Parse --> Chunk["Structure-Aware Chunker\n(Bab/Pasal/Page + Manifest Metadata)"]
        Chunk --> Emb1["Google AI Studio\nEmbedding API"]
        Emb1 --> PC[(Pinecone Starter\nVector Index)]
    end

    subgraph Online["2. Live Web App (Vercel Free Hobby Tier - Next.js TS)"]
        User["Student Browser\n(Stateless Chat UI)"] <--> API["Next.js API Route\n/api/chat (Streaming)"]
        API --> Rewrite["Query Rewriter\n(Gemini Flash - Turn 2+)"]
        Rewrite --> Emb2["Google AI Studio\nEmbedding API"]
        Emb2 --> PC
        PC --> Gen["Grounded Generator\n(Gemini Flash + Strict Prompt)"]
        Gen --> API
    end
```

### Stack & Free-Tier Constraints

| Component | Service / Tool | Free Tier Constraint | Design Mitigation |
| :--- | :--- | :--- | :--- |
| **LLM & Embeddings** | Google AI Studio (Gemini Flash + Gemini Embedding) | Strict RPM/RPD limits; free-tier data may be used by Google to improve models | Skip query-rewriting on Turn 1; surface friendly quota-exceeded popup; warn users not to paste personal data (NIM/KHS) |
| **Vector Database** | Pinecone Starter Tier | 2 GB storage, serverless free tier | ~1,000 pages ≈ 2,000–4,000 chunks (< 50 MB total)—well within limits |
| **Frontend + Backend** | Next.js (TypeScript) on Vercel Hobby | No cold-start sleep; 10–60s serverless execution limits | Use streaming responses (Server-Sent Events / AI SDK) so tokens stream immediately |
| **Ingestion Compute** | Google Colab (Free T4 GPU) | Ephemeral sessions (~12h max, GPU quota) | Process and checkpoint per document (save parsed Markdown to Google Drive before embedding) |
| **PDF Hosting (Citations)** | Official FILKOM URLs, Hugging Face Dataset, or GitHub Releases | Avoid bloating Vercel/Git repo with 100MB+ PDFs | Store stable `source_url` per document in `manifest.json`; append `#page=N` for deep links |

---

## 4. Ingestion Pipeline Specification (Google Colab)

Dirty academic PDFs (tables of SKS/kurikulum, scanned pages, SOP flowcharts) are the primary failure point in RAG. Running ingestion on a Colab T4 GPU solves this cleanly:

1. **Document Manifest (`manifest.json`)**
   Each PDF has an explicit metadata entry before ingestion:
   ```json
   {
     "doc_id": "pedoman-filkom-2024",
     "doc_title": "Pedoman Pendidikan FILKOM UB 2024/2025",
     "doc_type": "Pedoman Pendidikan",
     "effective_year": 2024,
     "source_url": "https://.../pedoman-filkom-2024.pdf"
   }
   ```
2. **GPU-Accelerated Parsing & OCR**
   - Use **Docling** (or **Marker**) on the Colab T4 GPU to extract text, preserve headings (`Bab`, `Pasal`), run OCR on scanned pages, and convert tables into clean **Markdown tables**.
   - For non-text figures/flowcharts (e.g., *Alur Pengajuan Skripsi*), extract image crops and call **Gemini Flash** (rate-limited) to generate concise textual descriptions inserted inline at that page's position.
   - Checkpoint parsed Markdown per document to Google Drive so interrupted Colab sessions don't lose progress.
3. **Structure-Aware Chunking**
   - Split by structural boundaries (`Bab` / `Pasal` / Markdown headers) first, then target **~500–800 tokens** with ~100-token overlap.
   - Keep Markdown tables intact inside a single chunk whenever possible (or repeat the table header row when splitting large tables).
4. **Pinecone Vector Metadata Schema**
   Each vector stores:
   - `doc_id` (string) — enables clean re-ingestion (delete by `doc_id` filter before re-upserting)
   - `doc_title` (string)
   - `page_number` (integer)
   - `section_title` (string, e.g., `"BAB IV - Pasal 15 Cuti Akademik"`)
   - `effective_year` (integer)
   - `source_url` (string)
   - `text` (string) — the Markdown chunk content

---

## 5. RAG Pipeline & Strict Grounding Specification

### Step 1: Multi-Turn Query Rewriting & Cross-Lingual Alignment
- **Turn 1:** Skip LLM rewrite if the query is already in Indonesian to conserve free-tier RPM.
- **Turn 2+ (or English queries):** Call Gemini Flash with the last 4–6 messages + latest question to produce a **standalone Indonesian search query** (since the regulatory corpus is primarily Indonesian, rewriting English queries into Indonesian significantly improves retrieval recall).

### Step 2: Retrieval
- Embed the standalone search query using the same Google AI Studio embedding model used during ingestion.
- Query Pinecone for `topK = 8` chunks.
- Apply a minimum cosine similarity threshold (tuned during evaluation, e.g., `0.45–0.55`). If zero chunks pass the threshold, skip generation and return the standard refusal response.

### Step 3: Strictly Grounded Generation
- Pass only the retrieved chunks (with their `doc_title`, `section_title`, `page_number`, and `source_url`) to Gemini Flash with a low temperature (`0.1–0.2`).
- **System Prompt Rules:**
  1. Answer **strictly** using the provided context chunks. Do not rely on outside knowledge or assume university policies.
  2. Respond in the **same language** as the user's latest message (Indonesian or English).
  3. Attach clickable inline citations for every regulatory claim: `[Doc Title, Hal. X](source_url#page=X)` (and mention `Bab`/`Pasal` when available).
  4. **Strict Refusal Policy:** If the provided context does not clearly answer the question (or is ambiguous/incomplete), state clearly that the rule is not found in the indexed documents and advise the student to confirm with **Bagian Akademik FILKOM UB**. Never fabricate deadlines, SKS numbers, or penalties.

---

## 6. User Experience & Edge Cases

- **Stateless Chat Interface:**
  - Clean single-page chat layout with a FILKOM-focused welcome state and 3–4 clickable sample questions (e.g., *"Syarat SKS untuk mengambil Skripsi?"*, *"Bagaimana prosedur cuti akademik?"*, *"What is the maximum study period for S1?"*).
  - Chat history stored only in browser memory / `localStorage`, with a **"New Chat"** button to reset context.
  - Streaming assistant responses with clickable inline citations plus a collapsible **"Sources"** footer listing referenced documents and pages.
- **Persistent Disclaimer Banner:**
  - Subtle banner/footer: *"Prototype AI assistant based on indexed FILKOM UB documents. Always verify critical academic decisions with Bagian Akademik FILKOM UB. Do not enter personal data (NIM, KHS, grades)."*
- **Quota / Rate-Limit Error UX:**
  - Backend catches Google AI Studio `429` / `RESOURCE_EXHAUSTED` errors and returns a structured `{ error: "QUOTA_EXCEEDED" }` response.
  - Frontend displays a clear modal/toast: *"The free-tier AI quota is currently reached. Please try again in a few minutes (or tomorrow if the daily limit was hit)."*

---

## 7. Evaluation & Definition of Done (v1)

Before sharing the prototype with FILKOM students, evaluate the live pipeline against a **Golden Test Set (25–35 questions)**:

| Category | Count | Purpose |
| :--- | :---: | :--- |
| **Factual Regulation Queries (ID & EN)** | 15–20 | Verify accurate extraction of rules, SKS, IPK, deadlines, and bilingual answers |
| **Table & Flowchart Queries** | 5–8 | Verify Colab GPU parsing preserved tables and SOP diagrams accurately |
| **Multi-Turn Follow-Ups** | 3–5 | Verify query-rewriting resolves pronouns/context across turns |
| **Out-of-Scope / Unanswerable** | 5–7 | Verify strict refusal (e.g., *"Kapan jadwal KRS semester depan?"*, *"Siapa dosen pembimbing saya?"*, fabricated rules) |

### Release Criteria (v1)
- **Hallucination Rate:** `0%` fabricated rules or numbers on the golden set.
- **Refusal Accuracy:** `100%` proper refusal on out-of-scope/unanswerable prompts.
- **Citation Accuracy:** `≥ 90%` of citations point to the exact correct document and page number (`#page=X` opens the right page).
- **Latency:** Streaming begins (`TTFT`) in `< 4 seconds` under normal API conditions.
- **Quota Resilience:** Simulated `429` error cleanly triggers the quota-exceeded UI message without crashing the chat state.

---

## 8. Key Risks & Mitigations

1. **Outdated or Conflicting Rules Across *Angkatan*:** Mitigated in v1 by indexing only the latest official documents, storing `effective_year` in metadata, and displaying the verification disclaimer.
2. **Broken Citation Links (`#page=X`):** Some PDF viewers (like Google Drive preview) ignore `#page=X`, whereas direct PDF URLs (e.g., Hugging Face Dataset raw URLs, GitHub Releases, or Cloudflare R2) honor `#page=X` natively in browser PDF viewers. **Recommendation:** Host PDFs on a direct-PDF URL (such as a public Hugging Face Dataset repo or official FILKOM direct `.pdf` links) so `#page=X` jumps straight to the exact page.
3. **Colab Ingestion Rate Limits:** Describing many diagrams with Gemini Flash may hit free-tier RPM limits. **Mitigation:** Add exponential backoff + per-document checkpointing to Google Drive.
4. **Google AI Studio Free-Tier Exhaustion:** Mitigated by skipping query-rewrite on Turn 1, debouncing user submissions, and showing a clear quota popup.

---

## 9. Implementation Roadmap

1. **Phase 1 — Corpus & Colab Ingestion Pipeline**
   - Gather 6–10 latest FILKOM UB PDFs, host them at direct `.pdf` URLs, and create `manifest.json`.
   - Build Colab notebook (`ingest.ipynb`) using Docling + Gemini Flash (for diagrams) + structure-aware chunker + Pinecone upsert.
   - Spot-check parsed Markdown tables and verify Pinecone metadata.
2. **Phase 2 — Next.js RAG App**
   - Scaffold Next.js (TypeScript) app with Tailwind CSS.
   - Implement `/api/chat` with multi-turn query rewriting, Pinecone retrieval, strict grounding prompt, streaming output, and `429` quota detection.
   - Build stateless chat UI with clickable `#page=X` citations, source list, disclaimer, and quota popup.
3. **Phase 3 — Evaluation & Tuning**
   - Run the 25–35 question golden test set (ID + EN + tables + refusals).
   - Tune chunk size, `topK`, similarity threshold, and system prompt until release criteria are met.
4. **Phase 4 — Free Deployment**
   - Deploy to Vercel Hobby Tier with environment variables (`GEMINI_API_KEY`, `PINECONE_API_KEY`, `PINECONE_INDEX`).
   - Run end-to-end smoke tests on the live URL and soft-launch to a small group of FILKOM students.
