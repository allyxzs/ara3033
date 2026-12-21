# Contributing to ARA 3033 · Myth Chronicler

Thank you for helping keep this chronicle accurate, respectful and trilingual. ARA 3033 is part of the **Tales** family: a local-first, trilingual (EN/PT/ES) dreams & fantasy agent that records myths, genealogies, variants and symbols.

## Principles

- **Local-first.** The agent runs entirely in the browser. Never add network calls, trackers, analytics or remote fonts. User entries stay in local storage.
- **i18n parity.** Every user-facing string exists in English, Português (pt-BR) and Español. If you add or change a string in one language, update all three READMEs and the guide in the same pull request.
- **Respect for traditions.** Distinguish attested material from composed or reconstructed tales. Never present invented content as an ancient or sacred source, and treat closed traditions only at a general level.
- **No build step.** Plain HTML, CSS and JavaScript in `index.html`; it must work opened directly from disk.

## Development

1. Fork and clone the repository.
2. Open `index.html` in a browser to try your change.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check that the page declares all three languages, keeps the Myth Chronicler identity, and contains no external network references.
4. Update `CHANGELOG.md` under an "Unreleased" heading.

## Pull requests

- Keep each pull request focused: one chronicle mode, one language fix, or one document at a time.
- Use a clear title, for example `Add Variants comparison table` or `Fix pt-BR genealogy labels`.
- Describe how you tested: the `node tests/run.mjs` output and the browser you opened.
- Screenshots are welcome for visual changes, in each affected language.

## Content contributions

New scenarios belong in `examples/scenarios.md`: a prompt, the mode, what the chronicler returns, and a follow-up, with Portuguese and Spanish summaries. Guide changes go in `docs/guide.md`, keeping the EN/PT/ES sections parallel.

## Code of conduct

Be kind and precise. Correct the record, not the person. When a tradition is discussed, name it respectfully and cite the kind of source you rely on.
