# Contributing to ARA 2622 — Earth Cartographer · Deserts

Thanks for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Principles
- **Local-first:** `index.html` must work offline from a single file. No accounts, no tracking, no external requests, no build step.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Change one language and update `README.md`, `README.pt-BR.md`, `README.es.md` and the matching `docs/guide.md` sections in the same change.
- **Role accuracy:** content is specific to an Earth Cartographer in Deserts (projections, datum, dune migration, wadi hydrography, water-point reliability). Generic filler is not accepted; never present old imagery as current.
- **Accessibility:** semantic HTML, visible focus, sufficient contrast, text that survives 200% zoom; map palettes must work in sunlight and for colour-vision deficiency.

## Development
1. Clone and open `index.html` in any modern browser — that is the whole setup.
2. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   CI (`.github/workflows/ci.yml`) uses Node 20; tests check file presence, trilingual parity markers and that the page stays self-contained.
3. Fix failing tests at the cause; only change an assertion if it is itself wrong, and explain why.

## Commits and pull requests
- One logical change per commit, clear imperative message (e.g. `Add dune-migration dating note`).
- Describe what changed, why, and how you verified it (`node tests/run.mjs` output, browsers checked).
- Update `CHANGELOG.md` for user-visible changes. Never commit secrets, precise sensitive locations, or files in `.gitignore`.

## Content guidelines
- State projection, datum, scale, imagery dates and accuracy whenever you describe a map.
- Record place-name variants across languages instead of silently choosing one.
- Keep translations natural; preserve numbers, units and warnings exactly across languages.

## Reporting issues
Include browser/version, language selected, steps to reproduce, and whether opened from disk or GitHub Pages. For translation issues, quote the exact string and suggest the correction.

## License
By contributing you agree your contribution is licensed under the repository `LICENSE`.
