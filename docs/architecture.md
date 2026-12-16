# DocCraft: proposed architecture

Proposal, not a decision. Confirm the stack with the maintainer before building (see AGENTS.md).

## Shape

A web app with a Python backend and a TypeScript frontend, runnable locally with one command. Single-user first; multi-user is out of scope for the MVP.

```
Browser (SvelteKit review UI)
   |  REST/JSON
   v
FastAPI backend (Python)
   |-- ingestion: PDF render + page images (PyMuPDF)
   |-- extraction: vision LLM call with per-type field schema
   |-- rules engine: pure Python module, no I/O
   |-- storage: SQLite (documents, extractions, corrections)
   |-- export: CSV writer
```

## Components

### Ingestion

- Accepts PDF uploads. Pages are rendered to images with PyMuPDF for the left pane and for the extraction call.
- Scanned-document OCR is a later phase; the MVP targets digital PDFs.

### Extraction

- A vision-capable LLM API receives the page images plus the document type's field schema and returns, per field: value, confidence, and the bounding box of the evidence on the page.
- The bounding box is what powers evidence linking in the UI. A field without located evidence is stored as "not found", never guessed.
- Privacy note: in the MVP, page images leave the machine and go to the model provider's API. This must be stated in the README of the built app, and a local-model extraction backend is a roadmap item.

### Rules engine

- Pure, testable module: input is the extracted field set for a document, output is a per-field verdict (validated, divergence with explanation, not found) plus document-level checks.
- MVP rules for NFS-e: items plus freight equals stated total; CNPJ format and check digits; issue date is a valid past date.
- Rules produce explanations in the reviewer's language, with the numbers involved, ready for the divergence card.

### Review UI (SvelteKit + TypeScript)

- Two-pane review screen matching [docs/design/doccraft-v2.png](design/doccraft-v2.png): document pane with evidence highlights, field pane with editable values and statuses.
- Field-to-evidence linking: selecting a field scrolls the document to and highlights its bounding box.
- Divergence resolution with exactly two outcomes (correct manually, keep as in document) and one primary action per state.
- Review queue sorted pending-first with next-pending navigation.

### Storage

- SQLite, single file, zero operations. Tables: documents, extractions, field values (read value, edited value, status, evidence box), rule verdicts, corrections log.
- The corrections log is append-only: who (in later multi-user phases), what changed, from what, to what, when, and whether the document value was kept.

### Export

- CSV of approved fields, one row per document, columns from the field schema.
- The corrections log exports too, so extraction quality is measurable outside the app.

## Stack summary

| Layer | Choice | Why |
| --- | --- | --- |
| Backend | Python 3.12+, FastAPI | PDF ecosystem and LLM client libraries |
| PDF | PyMuPDF | Rendering and coordinates in one library |
| Extraction | Vision LLM API behind a small interface | Provider can be swapped for a local model later |
| Rules | Pure Python, pytest | Testable without fixtures or network |
| Frontend | SvelteKit + TypeScript | Same stack as sibling CraftLab AI projects |
| Database | SQLite | Single file, no operations |
