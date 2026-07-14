# SentinelAI — Evidence-Only Research Intelligence Platform

A single-page web app that answers research questions **only** from documents you upload —
no pretraining knowledge, no invented facts, no hallucinated citations.

## What's in this folder

```
sentinelai-project/
├── index.html   ← the entire app (HTML + CSS + JS, no build step)
└── README.md    ← this file
```

That's it. There is no backend, no `npm install`, no server code — everything
(document parsing, the 3D scenes, the UI, and the calls to Claude) runs client-side
in a single HTML file.

## How to run it

Just open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
Double-click it, or serve the folder with any static file server, e.g.:

```bash
cd sentinelai-project
python3 -m http.server 8080
# then visit http://localhost:8080
```

> **Note:** The in-page calls to `https://api.anthropic.com/v1/messages` are designed to run
> inside Claude.ai's Artifacts environment, which proxies and authenticates those requests
> automatically. If you host `index.html` outside Claude.ai, those `fetch` calls will need
> your own Anthropic API key and a proxy/backend to attach it — the API should never be
> called directly from a browser with a raw key embedded in client code.

## What it does

Four modules, all grounded strictly in the documents you upload:

| Tab | Purpose |
|---|---|
| **Ask** | Answers a typed question using only the uploaded documents, with a `Source: filename, page N` citation after every claim. Replies with a fixed refusal sentence if the answer isn't in the documents. |
| **Contradictions** | Finds conflicting findings/numbers/claims across documents and explains the likely reason for the difference. |
| **Research Map** | Extracts concepts and relationships into a 3D, drag-to-rotate node graph (documents vs. concepts). |
| **Gaps** | Surfaces limitations/future-work patterns that recur across 2+ documents, with a confidence score. |

## How the "no hallucination" guarantee works

1. **Client-side parsing** — `.pdf` files are parsed with pdf.js (page by page); `.txt`/`.md`
   are read directly. Nothing is uploaded anywhere except to the model call itself.
2. **Context injection** — every model call includes the full extracted text of your
   documents, tagged with filename and page number.
3. **A locked system prompt** — instructs the model to use *only* that text, to cite every
   claim, to never invent a quote/page/filename, and to output an exact fallback sentence
   ("No supporting evidence was found within the uploaded documents.") when the answer
   isn't present.
4. **A hard client-side guard** — every tab refuses to call the model at all if no documents
   have been uploaded yet.

## Tech stack

- **Three.js r128** — the animated pond hero (ripple water, floating lily pads per document,
  drifting light particles) and the 3D research-map graph.
- **pdf.js 3.11** — in-browser PDF text extraction, no server upload required.
- **Vanilla JS/CSS/HTML** — no framework, no build tooling.
- **Claude (Anthropic API)** — `claude-sonnet-4-6`, called per-tab with the locked
  evidence-only system prompt described above.

## Color system

Derived from the lotus-pond reference palette:

| Token | Hex | Use |
|---|---|---|
| Dark green | `#0A3323` | primary background / deep water |
| Moss green | `#839958` | lily pads, active tab, document accents |
| Beige | `#F7F4D5` | primary text, highlights, particles |
| Rosy brown | `#D3968C` | citations, primary CTA, concept nodes |
| Midnight green | `#105666` | panels, glass cards, document nodes |

## Extending it

- Swap `model: "claude-sonnet-4-6"` in the three `callClaude` call sites if you want a
  different model.
- `max_tokens: 1000` is intentionally conservative — raise it in `index.html` if you need
  longer answers or bigger contradiction/gap lists.
- Per-document context is truncated to ~12,000 characters in `buildContext()` to keep
  requests fast; raise that limit for very long papers.
