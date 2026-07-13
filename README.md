#  ClinIQ Capstone — Pharmaceutical Document Intelligence

A Retrieval-Augmented Generation (RAG) pipeline that ingests raw, multi-section pharmaceutical PDF bundles, automatically splits them into their real logical sub-documents, extracts structured compliance data, and answers natural-language questions with cited sources — all running on a fully open-source, CPU-only stack (no external API keys required).

Built as a capstone project applying document classification, page-level boundary detection, FAISS retrieval with query routing, and local LLM inference to a real-world pharma document workflow.

## Overview

Pharmaceutical vendors ship compliance documentation as single PDF "blobs" that bundle several unrelated documents together — a cover letter, a certificate of quality, a packaging specification, a BSE/TSE declaration, and more, all in one file with no separators. ClinIQ Capstone takes one of these blobs and:

1. Splits it into its real logical sub-documents, page by page.
2. Classifies each sub-document into one of 7 pharmaceutical document types.
3. Extracts structured compliance fields (vendor, product, lot number, manufacture/expiration dates) into a queryable database with computed review status.
4. Indexes the content for semantic retrieval, routed by document type.
5. Answers user questions through a chat interface, with source citations and confidence scores — using either exact deterministic lookups or LLM-generated answers grounded in retrieved passages, depending on the question type.

## Key Features

**Document classification and splitting.** Every page is classified independently against a fixed set of pharmaceutical document types, and a genuine change in classified type is treated as decisive on its own to end one logical document and start the next — it doesn't need to consult a secondary boundary model to confirm. That secondary boundary check is only used for the genuinely ambiguous case: two consecutive pages of the *same* type, such as two separate Certificates of Quality back to back versus one certificate spanning two pages.

**Deterministic keyword pre-classification.** All 7 document types use fixed, distinctive boilerplate headings (e.g. a BSE/TSE page always references "transmissible spongiform encephalopathy," a Material Description page is always titled "Material Description Sheet"). These are matched with a keyword check before ever calling the LLM, which is faster, free, and immune to a small quantized model's phrasing drift — the LLM classification prompt is kept only as a fallback for genuinely unfamiliar page content.

**OCR fallback for scanned pages.** Pages with no embedded text layer are rendered at 300 DPI, grayscale/autocontrast-cleaned, and passed through Tesseract with a page-segmentation mode tuned for uniform document layouts, so scanned certificates and signed forms aren't silently skipped.

**Structured compliance extraction.** Each logical document has vendor, product, lot number, and relevant dates extracted via the LLM, with an automatically computed age and review-status tier (Current / Review Soon / Attention Required / Immediate Review) based on the most relevant date present.

**FAISS retrieval with query routing.** Questions are routed to the most relevant document type's index when the router is confident, falling back to a global index across all documents when it isn't — avoiding cross-document noise in the retrieved context without losing recall on ambiguous questions.

**Deterministic field lookup.** Structured factual questions ("What is the lot number?", "What's the expiration date?") are answered directly from the extracted compliance records — with disambiguation when multiple records share a document type — bypassing the LLM's answer-generation step entirely. This eliminates hallucination risk on exactly the kind of question where it matters most, and is faster than a full retrieval + generation round trip.

**Live progress streaming.** Document processing and chat responses are implemented as generators that yield incremental status updates, so a multi-page document (which can require a dozen or more sequential LLM calls on CPU) shows visible progress instead of appearing frozen.

**Graceful failure handling.** Errors during query processing surface a clear message in the chat instead of leaving the UI stuck mid-response.

## Architecture

```
PDF upload
   │
   ▼
extract_pdf_pages()          — PyMuPDF text extraction, Tesseract OCR fallback
   │
   ▼
analyze_document_structure() — per-page classification + boundary detection
   │                            → splits the blob into LogicalDocuments
   ▼
chunk_logical_document()     — block-aware chunking with page-level metadata
   │
   ├──► extract_compliance_fields()  — structured field extraction → ComplianceRecord
   │
   └──► embed + index into FAISS (global index + per-doc-type sub-indices)

User question
   │
   ▼
try_deterministic_lookup()   — structured field question? → answer directly, no LLM
   │  (miss)
   ▼
predict_query_document_type()— confidence-scored routing to a doc-type index
   │
   ▼
IntelligentRetriever          — FAISS similarity search (routed or global index)
   │
   ▼
generate_answer_with_sources()— local LLM generates a cited, confidence-scored answer
```

## Tech Stack

| Component | Choice |
|---|---|
| LLM | Phi-4-mini-instruct (3.8B, GGUF Q4_K_M), via `llama-cpp-python`, CPU-only |
| Embeddings | `BAAI/bge-small-en-v1.5` (sentence-transformers), with TF-IDF fallback |
| Vector search | FAISS (`IndexFlatL2`), global + per-document-type sub-indices |
| PDF parsing | PyMuPDF (block-based text extraction) |
| OCR | Tesseract, with grayscale/autocontrast preprocessing |
| UI | Gradio (`Blocks`, tabbed interface) |

No paid API keys are required — the entire pipeline runs on open-source models, suitable for a free-tier Colab CPU runtime.

## Document Types Supported

Cover Letter · Certificate of Quality · Packaging Specification · BSE/TSE Declaration · Material Description · Supplier Qualification · Chain of Custody

## Evaluation

The pipeline includes a built-in evaluation harness scored against a real 10-page, 8-document pharmaceutical PDF bundle (a Cytiva document set covering all 7 document types, including two separate Certificates of Quality back to back), measuring:

- **Field Accuracy** — exact-match rate on structured field questions
- **Numeric Accuracy** — relative error on quantitative answers
- **Retrieval Quality** — Recall@K, Mean Reciprocal Rank, Precision@K
- **Latency** — end-to-end response time per question
- **Robustness** — error rate across the test set
- **Readability** — token-overlap proxy for answer/reference similarity

## Known Limitations

- Two documents of the same type with no distinguishing document number on the page (e.g. two Certificates of Quality with identical formatting) rely on the boundary-detection model to tell them apart, since classification alone can't distinguish same-type pages. This is a genuine edge case worth noting rather than a bug — it's called out directly in the evaluation harness.
- CPU-only local LLM inference is inherently slower than a hosted API; a multi-page document can take several minutes to fully process on a free-tier Colab CPU runtime.
- Classification for document types not covered by the built-in keyword signatures falls back to LLM judgment, which — like any small quantized model — is less reliable than the deterministic keyword path.

## Setup

1. Open the notebook in Google Colab (GPU not required).
2. Run all cells top to bottom — this installs dependencies, downloads the Phi-4-mini-instruct GGUF model (~2.5 GB) and the embedding model, and launches the Gradio interface.
3. Open the public URL printed by the launch cell.
4. Upload a pharmaceutical PDF bundle in the **Upload & Process** tab.
5. Ask questions in the **Ask Questions** tab, or browse extracted records in the **Compliance Database** tab.

## Testing

The pipeline logic was verified two ways during development: direct function-level tests against a stubbed LLM and embedding model (covering classification, boundary detection, compliance extraction, deterministic lookup, and retrieval routing), and real end-to-end HTTP tests driving the actual Gradio interface via `gradio_client` — uploading a file through the real upload component and sending real chat messages through the real send button — to catch UI-wiring issues that direct function calls can't.
