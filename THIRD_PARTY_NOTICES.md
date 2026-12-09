# Third-party software

Proton bundles these open-source libraries:

| Library | Version | License |
|---|---|---|
| [pdf.js](https://github.com/mozilla/pdf.js) (`pdfjs-dist`) | 4.10.38 | Apache-2.0 |
| [StPageFlip](https://github.com/Nodlik/StPageFlip) (`page-flip`) | 2.0.7 | MIT |
| [tesseract.js](https://github.com/naptha/tesseract.js) + tesseract.js-core (`app/public/ocr/`) | 7.0.0 | Apache-2.0 (licence files in that folder) |
| Tesseract trained data, English + Hindi (`@tesseract.js-data/*` 4.0.0_best_int) | 4.0.0 | Apache-2.0 |
| pdf.js CMaps and standard fonts (`app/public/pdfjs/`) | — | see `LICENSE`, `LICENSE_FOXIT` and `LICENSE_LIBERATION` in that folder |

Build tools (not shipped): Vite (MIT), TypeScript (Apache-2.0).

## Media
- `app/public/sounds/turn1-4.mp3`: cut from “Turning pages.wav” by bdunis4 on Freesound, **CC0 (public domain)**.
- `app/public/sample/proton-guide.pdf`: written for Proton (original content).

## Online services (only when you use the feature)
- Define a word: Wiktionary REST API (`en.wiktionary.org`), definitions under CC BY-SA.
- Open from a link: downloads the PDF straight from the address you paste (e.g. arxiv.org).
- arXiv papers: PDF and HTML versions are fetched from `arxiv.org` (no account, no key). Thank you to arXiv for use of its open access interoperability. Each paper keeps its own licence.
- Paper details (references, cited-by, abstract): OpenAlex API (`api.openalex.org`), data released under CC0. No personal data is sent.
- Hindi translation: done on the device by the browser's built-in Translator (Chrome) or Apple's Translation framework (Mac app). Only if neither exists, an optional "Open in Google Translate" link is shown; nothing is sent unless you click it.
- Wikipedia preview: asks the Wikipedia API (`en.wikipedia.org`, `hi.wikipedia.org`) only for the words you select and press "Wiki" on. Text under CC BY-SA.
- Today on arXiv: the Mac app reads arXiv's public RSS (`rss.arxiv.org`); the website uses OpenAlex. Thank you to arXiv for use of its open access interoperability.
- Quantum pack glossary and Bloch sphere: written for Proton (original content).

## Phase 1 (desktop reading) data sources
- Citation summaries: abstracts and citation counts from OpenAlex (CC0), fetched only when you click a citation; cached on your device.
- arXiv search: in the browser through OpenAlex; in the Mac app through arXiv's public API (export.arxiv.org). Thank you to arXiv for use of its open access interoperability. Only the words you type are sent.

## Phase 2 (study tools)
- Flashcard scheduling follows the FSRS-5 algorithm (Free Spaced Repetition Scheduler, by Jarrett Ye and the open-spaced-repetition project), written for Proton from the published formulas and default parameters. No FSRS code is included.
- Confusion heatmap, Feynman ladder, explain-back, claim → evidence map, typed links and question-first notes are rule-based and run entirely on your device; their data stays in this browser / app (and in your backup file).
