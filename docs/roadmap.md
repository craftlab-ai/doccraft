# DocCraft: roadmap

## Phase 1: MVP

One document type end to end: Brazilian NFS-e service invoices.

- Upload a single digital PDF; render it in the document pane.
- Fixed field schema: number, issuer CNPJ, issue date, line items (description, quantity, unit price, value), freight, total.
- Vision-LLM extraction with evidence bounding boxes and per-field status.
- Rules: total consistency (items + freight vs stated total), CNPJ format and check digits, valid past issue date.
- Two-pane review UI matching the approved mockup: editable fields, evidence highlighting, divergence card with the two resolutions, one primary action per state.
- Approve and export to CSV. Corrections logged.
- Synthetic demo documents only; no real invoices in the repo or in screenshots.

Done when: a synthetic invoice with a planted R$ divergence can be uploaded, reviewed, resolved and exported, with the correction visible in the log.

## Phase 2: review queue

- Batch upload and a queue sorted pending-first.
- Next-pending navigation to clear the queue without returning to a list.
- Corrections/retention metrics screen: correction rate per field, most-corrected fields.

## Phase 3: more document types

- NF-e, boletos, generic receipts.
- Document-type detection on upload.
- Field schema editor (define fields and rules per type without code changes).

## Phase 4: learning and access

- Use accepted corrections as few-shot examples for extraction of similar documents.
- Local-model extraction backend so documents can stay on the machine.
- Public API and webhooks for approved documents.
