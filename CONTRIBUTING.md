# Contributing to ARA 3094 — Fantasy Guide · Magic Mirrors

Welcome, fellow guide. ARA 3094 is a single-file, local-first, trilingual (EN/PT/ES) agent page: no build step, no dependencies, no network calls. Contributions should keep the crossing safe and the return certain.

## Ground rules

- **Local-first, always.** `index.html` must never call `fetch`, `XMLHttpRequest`, or `WebSocket`, and must not load remote fonts, images, or scripts. Travelers' notes live in `localStorage` only.
- **One file, no build.** The whole agent ships as `index.html` with embedded data. Do not add bundlers, frameworks, or package manifests.
- **i18n parity.** Every user-facing string exists in English, Portuguese, and Spanish. Embedded content keeps its shape: 6 facts, 6 items, 4 glossary terms, 3 quiz questions — each fully trilingual. If you add a string in one language, add it in all three in the same commit; a guide speaks the traveler's language on both sides of the glass.
- **Accessibility.** Keep the viewport meta, semantic landmarks, visible focus, and keyboard operability. The language switcher must remain reachable by keyboard.
- **The guide's voice.** New lore follows the house style: threshold etiquette, epithets over full names, bargains priced in specifics, and always a way back before the light changes.

## Before you commit

Run the test suite — it is the same check CI runs:

```bash
node tests/run.mjs
```

It verifies the viewport, the tool hook, `localStorage` usage, EN/PT/ES presence, the absence of network APIs, required repository files, and the embedded content counts and trilingual parity. A green `OK ara3094` is required before opening a pull request.

## Workflow

1. Fork and create a branch named for the change (e.g. `feat/anchor-objects`, `fix/quiz-es`).
2. Make focused commits with imperative summaries ("Add anchor objects to guide", not "updates").
3. Update `CHANGELOG.md` under an Unreleased heading for user-visible changes.
4. Run `node tests/run.mjs`, then open the pull request describing what changed and how you verified it in all three languages.

## Documentation changes

`docs/guide.md` and `examples/scenarios.md` are trilingual too: full sections in EN, PT, and ES for the guide; three scenarios in English with PT/ES summaries for the examples. Keep epithets, threshold names, and return phrases consistent across languages — they are safety equipment, not decoration.

## License

By contributing, you agree that your contributions are licensed under the repository's `LICENSE`.
