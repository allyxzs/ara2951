# Contributing to ARA 2951 — Organizer · Houseplants

Thank you for helping ARA 2951 keep collections mapped, labeled, and scheduled. It is a local-first, trilingual (EN/PT/ES) home agent: one `index.html`, docs in `docs/`, examples in `examples/`, tests in `tests/`.

## Local-first principles
- No accounts, analytics, trackers, or network calls; the page must work offline from a plain file.
- Inventory data stays in the browser. Never add a backend or third-party script.
- Zero dependencies: vanilla HTML, CSS, and JavaScript.
- Examples use fictional people, homes, and collections.

## Running the tests
With Node.js 20+:

```bash
node tests/run.mjs
```

The suite checks page structure, the three READMEs, the banner, and i18n parity. Run it before committing and keep CI (`.github/workflows/ci.yml`) green.

## i18n parity (EN / PT / ES)
- Every user-facing string exists in English, Portuguese (pt-BR), and Spanish.
- Keep equal numbers of facts, steps, and sections per language; tests count them.
- Update `README.md`, `README.pt-BR.md`, `README.es.md` together and mirror `docs/guide.md` changes in all three sections.

## Organizer content guidelines
- Advice should cover inventory, zones, labels, schedules, supplies, and repotting queues with concrete steps.
- Always include quarantine for new or pest-suspected plants.
- Schedules mean checks before watering, never blind automatic watering.

## Making changes
1. Open or pick an issue.
2. Small focused commits with clear messages.
3. Run `node tests/run.mjs` and check `index.html` in all three languages.
4. Update `CHANGELOG.md` under "Unreleased".
5. Open a pull request explaining changes and testing.

## Style
Two-space indentation, semantic accessible HTML, keyboard-friendly controls, no inline handlers.

Contributions are licensed under the MIT License in `LICENSE`.
