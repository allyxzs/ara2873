# Contributing to ARA 2873 — Time Chronicler · Ancient Festivals

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` works offline; no accounts, trackers, or network calls for core features.
- **No false precision:** date conversions show calendar, epoch, intercalation, and uncertainty range.
- **i18n parity:** EN, PT-BR, and ES strings and the three READMEs change together.

## Before you commit
1. Open `index.html` locally; check language switching and keyboard access.
2. Run:

   ```bash
   node tests/run.mjs
   ```

3. Small, descriptive, single-concern commits.

## Content guidelines
- Cite calendar tables; flag anachronisms; consistent month/festival names across languages.
- Accessibility: semantic headings, alt text, contrast.
