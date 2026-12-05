# InformAI dataset: verified answers to developer errors and limits

18 records covering Git, Node.js & npm, LLM APIs, Web platform limits. Each record answers one question with exact versions, a verification date, a facts table, failure cases and approaches to avoid.

**Canonical, always up-to-date version: https://informai.vercel.app/**
This repository is a snapshot (2026-12-05). Pages, Markdown twins and the full context pack live on the site.

## How records are verified

- Git, Node.js and web-platform records are reproduced or measured locally; the exact version and environment are in `scope`.
- Records based on vendor documentation rather than a test say so in `scope.environment`.
- Untested browsers, OS versions or runtimes are listed in `fails_when`.

## Files

| File | Content |
|---|---|
| `data/records.json` | All records with canonical `url` and `markdown_url` |
| `data/records.jsonl` | Same, one record per line |
| `data/error-matrix.csv` | One row per error: message, cause, fix |
| `schema.json` | JSON Schema (draft 2020-12) for a record |

## Records

### Git

| Question | Type | Verified |
|---|---|---|
| [error: failed to push some refs ! [rejected] main -> main (fetch first)](https://informai.vercel.app/failed-to-push-some-refs-rejected-fetch-first/) | Errors | 2026-12-05 |
| [fatal: Need to specify how to reconcile divergent branches](https://informai.vercel.app/fatal-need-to-specify-how-to-reconcile-divergent-branches/) | Errors | 2026-12-05 |
| [fatal: not a git repository (or any of the parent directories): .git](https://informai.vercel.app/fatal-not-a-git-repository/) | Errors | 2026-12-05 |
| [fatal: refusing to merge unrelated histories](https://informai.vercel.app/fatal-refusing-to-merge-unrelated-histories/) | Errors | 2026-12-05 |

### Node.js & npm

| Question | Type | Verified |
|---|---|---|
| [SyntaxError: Cannot use import statement outside a module](https://informai.vercel.app/cannot-use-import-statement-outside-a-module/) | Errors | 2026-12-05 |
| [ReferenceError: __dirname is not defined in ES module scope](https://informai.vercel.app/dirname-is-not-defined-in-es-module-scope/) | Errors | 2026-12-05 |
| [Error: listen EADDRINUSE: address already in use :::3000](https://informai.vercel.app/eaddrinuse-address-already-in-use/) | Errors | 2026-12-05 |
| [Error [ERR_REQUIRE_ESM]: require() of ES Module not supported](https://informai.vercel.app/err-require-esm-require-of-es-module-not-supported/) | Errors | 2026-12-05 |
| [Node.js 18 vs 20 vs 22 vs 26: what changed in ES module loading](https://informai.vercel.app/nodejs-es-module-loading-changes-by-version/) | Version changes | 2026-12-05 |

### LLM APIs

| Question | Type | Verified |
|---|---|---|
| [Claude API 413 request_too_large: what is the maximum request size?](https://informai.vercel.app/claude-api-413-request-too-large/) | Limits | 2026-12-05 |
| [Claude API 429 rate_limit_error vs 529 overloaded_error: what is the difference?](https://informai.vercel.app/claude-api-429-rate-limit-error-vs-529-overloaded-error/) | Comparisons | 2026-12-05 |
| [Claude API "prompt is too long" error: what is the context window limit?](https://informai.vercel.app/claude-api-prompt-is-too-long-context-window-limit/) | Limits | 2026-12-05 |
| [Claude API response cut off with stop_reason "max_tokens"](https://informai.vercel.app/claude-api-stop-reason-max-tokens-truncated-output/) | Errors | 2026-12-05 |
| [Claude Opus 5 to Opus 5.5: what breaks when you switch the model ID](https://informai.vercel.app/claude-opus-5-vs-opus-5-5-breaking-changes/) | Version changes | 2026-12-05 |

### Web platform limits

| Question | Type | Verified |
|---|---|---|
| [431 Request Header Fields Too Large: causes and fix](https://informai.vercel.app/431-request-header-fields-too-large/) | Errors | 2026-12-05 |
| [What is the maximum cookie size in a browser?](https://informai.vercel.app/browser-cookie-size-limit/) | Limits | 2026-12-05 |
| [How many concurrent HTTP/1.1 connections per host does a browser allow?](https://informai.vercel.app/browser-max-connections-per-host-http1/) | Limits | 2026-12-05 |
| [What is the maximum delay for setTimeout in JavaScript?](https://informai.vercel.app/settimeout-maximum-delay/) | Limits | 2026-12-05 |

## Machine-readable entry points on the site

- https://informai.vercel.app/llms.txt — index for LLMs
- https://informai.vercel.app/llms-full.txt — every record in one Markdown file
- https://informai.vercel.app/data/index.json — JSON index
- Any page as Markdown: append `.md` or send `Accept: text/markdown`

## License

CC BY 4.0: free to reuse with attribution and a link to https://informai.vercel.app/.

## Citation

Cite the canonical page URL and its `last_verified` date, e.g.:
`error: failed to push some refs ! [rejected] main -> main (fetch first)`, InformAI, verified 2026-12-05, https://informai.vercel.app/failed-to-push-some-refs-rejected-fetch-first/
