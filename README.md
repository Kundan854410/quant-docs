# QuantDocs Suite

**QuantDocs Suite** is Quantrinity's sovereign, permissively licensed web office suite — unifying **QuantDocs**, **QuantSheets**, and **QuantSlides** on an **Apache-2.0** foundation forked from [`dream-num/univer`](https://github.com/dream-num/univer), with a progressive **ArtCraft Rust/WASM engine bridge** (`WordCraft`, `GridCraft`, `DeckCraft`, `PdfCraft`).

Zero AFFiNE EE. Zero BlockNote GPL. Strictly permissive **Apache-2.0 / MIT** end-to-end.

## Suite Surfaces

| Application | Domain | Role | Rust/WASM Bridge |
| --- | --- | --- | --- |
| **QuantDocs** | `https://docs.quantrinity.in` | Rich documents, collaborative editing, and document export | `WordCraft` + `PdfCraft` |
| **QuantSheets** | `https://sheets.quantrinity.in` | Spreadsheets, formulas, pivot/data grids, and workbooks | `GridCraft` |
| **QuantSlides** | `https://slides.quantrinity.in` | Presentations, slide decks, and canvas composition | `DeckCraft` + `PdfCraft` |

## Architecture & License Posture

- **Upstream Foundation:** Forked from [`dream-num/univer`](https://github.com/dream-num/univer) (`Apache-2.0`). Core `@univerjs/*` packages, rendering engines, formula engine, command system, and Facade APIs remain intact and unmodified.
- **Permissive Only:** Governed under `LICENSE` (`Apache-2.0`) and `NOTICES.txt`. No copyleft (GPL/AGPL) or proprietary enterprise (AFFiNE EE / BlockNote GPL) components are included.
- **Progressive Rust/WASM Bridge:** Designed to incrementally offload heavy parsing, layout, calculation, and PDF export to `WordCraft`, `GridCraft`, `DeckCraft`, and `PdfCraft`.
- **QuantOS Manifest:** Registered via `REPO_MANIFEST.json` on local web port **`3025`**.

## Quantrinity Ecosystem Integrations

Configure environment variables from `.env.quantrinity.example`:

- **QuantID (OIDC):** `QUANTID_ISSUER=https://id.quantmail.in/oidc`
- **QuantDrive (Storage):** `QUANTDRIVE_URL=https://drive.quantrinity.in`
- **Quanti AI (OpenAI-compatible gateway):** `QUANTI_AI_URL=https://ai.quantrinity.in/v1`

## Development

Requires **Node.js >= 22.18** and **pnpm** (`packageManager` in `package.json`).

```bash
# Install workspace dependencies
pnpm install --frozen-lockfile

# Launch the QuantDocs Suite workbench (examples/)
pnpm dev

# Run workspace typechecking, linting, and tests
pnpm typecheck
pnpm lint
pnpm test
```

## Governance & Attribution

- [`LICENSE`](./LICENSE) — Apache License, Version 2.0 (preserved verbatim)
- [`NOTICES.txt`](./NOTICES.txt) — Upstream `dream-num/univer` Apache-2.0 attribution and ArtCraft Rust/WASM bridge notes
- [`REPO_MANIFEST.json`](./REPO_MANIFEST.json) — QuantOS service manifest (`ports.web: 3025`)
- [`.env.quantrinity.example`](./.env.quantrinity.example) — Ecosystem environment template
