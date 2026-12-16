# DocCraft

Extract structured data from business documents and review every field with its evidence on screen.

DocCraft is an open source document data extraction tool. The document (a PDF or scanned invoice) stays on the left, the extracted fields appear as editable values on the right, and each field is linked to the exact spot in the document it was read from. Rule-based checks flag discrepancies for manual review instead of silently approving them. When the review is done, export to CSV.

**Status: planning.** The concept is validated as an approved interface mockup; there is no code yet. The documents below are the specification to build from.

![DocCraft review screen mockup](docs/design/doccraft-v2.png)

The mockup shows the review screen working on a synthetic Brazilian service invoice (NFS-e): extracted fields with per-field status, a divergence card for a R$ 300 mismatch between the item sum and the stated total, the evidence highlighted in the document, and one primary action per state.

## Documentation

- [docs/concept.md](docs/concept.md): what the product is, the review loop, and the interface principles
- [docs/architecture.md](docs/architecture.md): proposed stack and components
- [docs/roadmap.md](docs/roadmap.md): MVP scope and later phases
- [AGENTS.md](AGENTS.md): build instructions for coding agents

## Principles

- Evidence first: every extracted value points to where it came from. Clicking a field highlights its origin in the document.
- No invented data: a value that is not in the document stays empty and is marked "not found".
- Discrepancies go to a human: rule failures block auto-approval and ask for a manual decision.
- Everything reviewable: corrections are logged so extraction quality can be measured and improved.

## License

MIT
