# DocCraft: product concept

Status: concept validated as an approved interface mockup ([docs/design/doccraft-v2.png](design/doccraft-v2.png)). No code exists yet.

## What it is

DocCraft turns business documents (invoices, receipts, forms) into structured, reviewed data. The core loop:

1. A document comes in (PDF upload; scanned images later).
2. An extraction pass reads the fields defined by the document type's schema, keeping the coordinates of where each value was found.
3. A rules engine checks the extraction (arithmetic consistency, document identifiers, dates).
4. A human reviews the result on a two-pane screen: document on the left, editable fields on the right. Clicking a field highlights its evidence in the document.
5. Approved documents export to CSV. Corrections are logged.

The target user is a small business or backoffice team that today retypes invoices into a spreadsheet.

## The review screen (as designed in the mockup)

- **Left pane: the document.** Rendered large enough to read. Evidence for the selected field is highlighted in place; field tags (number, CNPJ, date, total) sit next to the values they back.
- **Right pane: extracted fields.** Editable, each with a status: validated (green), divergence (amber), not found (gray). A value absent from the document stays empty; the system never invents one.
- **Divergence card.** When a rule fails, an amber card explains the mismatch in plain language (the mockup: items plus freight sum to R$ 4,530.00 but the document states R$ 4,830.00, a R$ 300.00 difference) and offers the two resolutions: correct manually, or keep the value as it appears in the document.
- **One primary action per state.** The top bar always has exactly one emphasized action: "Approve and export" when reviewable, the divergence resolution when a problem is active. Secondary actions (discard, export CSV) stay quiet.
- **Amber means active problem only.** Amber is reserved for the divergence that needs a decision now, never for decoration or passive information.

## Interface principles

- Identity comes from typography, density and behavior, not decoration. No generic UI-kit cards, gradients or illustrations.
- The read value and the rule result are separate things: the field shows what the document says; the rule engine's verdict lives in the status and the divergence card. Never overwrite the read value with a computed one.
- Pending work comes first: the review queue sorts documents that need a decision to the top, with a "next pending" path that lets the reviewer clear the queue without hunting.
- Everything the reviewer does is recorded: corrections and kept-as-is decisions go into a correction/retention log that later phases use to measure and improve extraction.

## Demo data

All documents and values in the mockup are synthetic. The repository and its screenshots must never contain real invoices, real CNPJs or real personal data.
