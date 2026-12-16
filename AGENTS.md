# AGENTS.md: build instructions for DocCraft

Read this file fully before writing any code. The product spec is the set of documents in [docs/](docs/); the approved visual target is [docs/design/doccraft-v2.png](docs/design/doccraft-v2.png). If any document disagrees with this file, the docs win.

## Current status

Planning stage. The concept is validated as a mockup only. Building has not been authorized yet. Before writing code, confirm with the maintainer:

1. The stack in [docs/architecture.md](docs/architecture.md) is accepted (Python/FastAPI backend, SvelteKit/TypeScript frontend, SQLite).
2. Which vision LLM provider and API key to use for extraction, given that document page images leave the machine.
3. That phase 1 scope in [docs/roadmap.md](docs/roadmap.md) is the target.

## Build order

1. Rules engine first, with tests. It is pure Python and needs no other component.
2. Storage schema and ingestion (PDF upload, page render).
3. Extraction behind a provider interface, with a fixture-backed fake provider for development and tests.
4. Review UI matching the mockup.
5. CSV export and corrections log.

## Conventions

- All code, comments, docs and commit messages in English.
- Never commit email addresses, real names, real invoices, real CNPJs or any real personal data. Demo content is synthetic only.
- Identity comes from typography, density and behavior: no generic UI-kit look, no gradients, no decorative illustrations. Follow the mockup.
- Amber is reserved for an active problem that needs a decision. Do not use it for passive information.
- One primary action per state. If a screen seems to need two, the state model is wrong; revisit it.
- The read value (what the document says) and the rule verdict are stored and displayed separately. Never overwrite one with the other.
- A value absent from the document stays empty with status "not found". The system never invents values.
- Every extracted field stores its evidence bounding box; a field without located evidence is "not found".

## Workflow

- The default branch is protected. All changes land via pull request; the maintainer merges each PR personally.
- Keep PRs small and scoped to one roadmap item.
- Run tests before opening a PR: rules engine unit tests, and a fixture-based end-to-end test of the phase-1 "done when" scenario.
