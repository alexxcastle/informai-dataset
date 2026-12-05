---
pretty_name: InformAI verified developer answers
language:
- en
license: cc-by-4.0
tags:
- developer-errors
- technical-limits
- git
- nodejs
- llm-api
- web-platform
size_categories:
- n<1K
configs:
- config_name: default
  data_files: data/records.jsonl
---

# InformAI dataset: verified answers to developer errors and limits

38 records covering Git, Node.js & npm, LLM APIs, Web platform limits. Each record answers one question with exact versions, a verification date and method, a facts table, failure cases and approaches to avoid.

**Canonical, always up-to-date version: https://informai.vercel.app/**
This is a snapshot generated on 2026-12-05. Pages, Markdown twins and context packs live on the site.

License: Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`. Attribution: link the canonical page URL.

## How records are verified

| `verification_method` | Meaning |
|---|---|
| `reproduced` | Reproduced locally with the stated versions |
| `measured` | Measured locally with a test script |
| `documentation` | Taken from vendor documentation; not reproduced |
| `mixed` | Partly reproduced, partly from vendor changelogs/documentation |

Exact versions and environment are in `scope`; untested browsers, OS versions or runtimes are listed in `fails_when`.

## Files

| File | Content |
|---|---|
| `data/records.jsonl` | One record per line, with canonical `url`, `markdown_url`, `json_url` |
| `data/records.json` | Same records as one JSON document |
| `data/error-matrix.csv` | One row per error: message, cause, fix |
| `schema.json` | JSON Schema (draft 2020-12) for a record |
| `LICENSE` | CC BY 4.0 license text |

## Records

### Git

| Question | Type | Status | Reported since | Verification | Verified |
|---|---|---|---|---|---|
| [error: failed to push some refs ! [rejected] main -> main (fetch first)](https://informai.vercel.app/failed-to-push-some-refs-rejected-fetch-first/) | Errors | workaround_verified | 2013-03 | reproduced | 2026-12-05 |
| [fatal: Need to specify how to reconcile divergent branches](https://informai.vercel.app/fatal-need-to-specify-how-to-reconcile-divergent-branches/) | Errors | workaround_verified | 2021-10 | reproduced | 2026-12-05 |
| [fatal: not a git repository (or any of the parent directories): .git](https://informai.vercel.app/fatal-not-a-git-repository/) | Errors | workaround_verified | long-standing | reproduced | 2026-12-05 |
| [fatal: refusing to merge unrelated histories](https://informai.vercel.app/fatal-refusing-to-merge-unrelated-histories/) | Errors | workaround_verified | 2016-06 | reproduced | 2026-12-05 |
| [Git 2.55 to 2.56: exit code and output changes that break scripts](https://informai.vercel.app/git-2-56-help-exit-code-and-output-changes/) | Version changes | breaking_change | 2026-09 | mixed | 2026-12-05 |
| [Git CVE-2026-111760 recursive clone RCE: which Git versions are fixed?](https://informai.vercel.app/git-cve-2026-111760-fixed-versions/) | Procedures | resolved | 2026-10 | mixed | 2026-12-05 |
| [Git for Windows bundled Brotli and CVE-2026-111497: which version is fixed?](https://informai.vercel.app/git-for-windows-brotli-cve-2026-111497-fixed-version/) | Procedures | resolved | 2026-10 | documentation | 2026-12-05 |
| [Git Bash: unzip: command not found after Git for Windows 2.56.1(2)](https://informai.vercel.app/git-for-windows-unzip-command-not-found/) | Errors | breaking_change | 2026-12 | mixed | 2026-12-05 |
| [GitHub Desktop 3.6.10+ fetch and pull take minutes on Windows](https://informai.vercel.app/github-desktop-3-6-10-fetch-pull-slow-windows/) | Errors | active_bug | 2026-11 | documentation | 2026-12-05 |

### Node.js & npm

| Question | Type | Status | Reported since | Verification | Verified |
|---|---|---|---|---|---|
| [assert.deepStrictEqual throws RangeError: Maximum call stack size exceeded on Error.cause](https://informai.vercel.app/assert-deepstrictequal-rangeerror-self-referencing-cause/) | Errors | active_bug | 2026-11 | reproduced | 2026-12-05 |
| [SyntaxError: Cannot use import statement outside a module](https://informai.vercel.app/cannot-use-import-statement-outside-a-module/) | Errors | workaround_verified | long-standing | reproduced | 2026-12-05 |
| [ReferenceError: __dirname is not defined in ES module scope](https://informai.vercel.app/dirname-is-not-defined-in-es-module-scope/) | Errors | workaround_verified | long-standing | reproduced | 2026-12-05 |
| [Error: listen EADDRINUSE: address already in use :::3000](https://informai.vercel.app/eaddrinuse-address-already-in-use/) | Errors | workaround_verified | long-standing | reproduced | 2026-12-05 |
| [Error [ERR_REQUIRE_ESM]: require() of ES Module not supported](https://informai.vercel.app/err-require-esm-require-of-es-module-not-supported/) | Errors | workaround_verified | long-standing | reproduced | 2026-12-05 |
| [Node.js 26 to 27 alpha: what breaks (V8 15.6, heap limit, OpenSSL)](https://informai.vercel.app/nodejs-26-to-27-alpha-breaking-changes/) | Version changes | breaking_change | 2026-10 | documentation | 2026-12-05 |
| [Node.js 18 vs 20 vs 22 vs 26: what changed in ES module loading](https://informai.vercel.app/nodejs-es-module-loading-changes-by-version/) | Version changes | breaking_change | 2024-12 | mixed | 2026-12-05 |
| [Node.js November 2026 security release: which versions to upgrade to?](https://informai.vercel.app/nodejs-november-2026-security-release-versions/) | Procedures | resolved | 2026-11 | mixed | 2026-12-05 |
| [npm warn install-scripts: package had install scripts blocked (npm 12 allowScripts)](https://informai.vercel.app/npm-12-install-scripts-blocked-allowscripts/) | Errors | breaking_change | 2026-07 | reproduced | 2026-12-05 |
| [nvm install node or setup-node "latest" installs Node.js 27.0.0-alpha](https://informai.vercel.app/nvm-install-node-installs-27-alpha/) | Procedures | resolved | 2026-10 | mixed | 2026-12-05 |

### LLM APIs

| Question | Type | Status | Reported since | Verification | Verified |
|---|---|---|---|---|---|
| [Anthropic Python SDK 2.0 / TypeScript SDK 1.0: what breaks when upgrading](https://informai.vercel.app/anthropic-sdk-major-versions-2026-10-21-breaking-changes/) | Version changes | breaking_change | 2026-10 | documentation | 2026-12-05 |
| [Claude API 413 request_too_large: what is the maximum request size?](https://informai.vercel.app/claude-api-413-request-too-large/) | Limits | workaround_verified | 2026-10 | documentation | 2026-12-05 |
| [Claude API 429 rate_limit_error vs 529 overloaded_error: what is the difference?](https://informai.vercel.app/claude-api-429-rate-limit-error-vs-529-overloaded-error/) | Comparisons | workaround_verified | long-standing | documentation | 2026-12-05 |
| [Claude API "prompt is too long" error: what is the context window limit?](https://informai.vercel.app/claude-api-prompt-is-too-long-context-window-limit/) | Limits | workaround_verified | long-standing | documentation | 2026-12-05 |
| [Claude API response cut off with stop_reason "max_tokens"](https://informai.vercel.app/claude-api-stop-reason-max-tokens-truncated-output/) | Errors | workaround_verified | long-standing | documentation | 2026-12-05 |
| [Claude API 400 on temperature, top_p or top_k with anthropic-version 2026-10-21](https://informai.vercel.app/claude-api-temperature-400-api-version-2026-10-21/) | Errors | breaking_change | 2026-10 | documentation | 2026-12-05 |
| [Claude Opus 4.8 speed: "fast" returns an error after 2026-11-30](https://informai.vercel.app/claude-opus-4-8-fast-mode-removed-speed-fast-error/) | Errors | breaking_change | 2026-11 | documentation | 2026-12-05 |
| [Claude Opus 5 to Opus 5.5: what breaks when you switch the model ID](https://informai.vercel.app/claude-opus-5-vs-opus-5-5-breaking-changes/) | Version changes | breaking_change | 2026-09 | documentation | 2026-12-05 |
| [claude-sonnet-4-5 returns 404 not_found_error: model retired on 2026-11-30](https://informai.vercel.app/claude-sonnet-4-5-retired-404-not-found-error/) | Errors | breaking_change | 2026-11 | documentation | 2026-12-05 |
| [Claude API: Invalid signature in thinking block, bound to a different conversation](https://informai.vercel.app/claude-thinking-block-bound-to-different-conversation/) | Errors | workaround_verified | 2026-11 | documentation | 2026-12-05 |

### Web platform limits

| Question | Type | Status | Reported since | Verification | Verified |
|---|---|---|---|---|---|
| [431 Request Header Fields Too Large: causes and fix](https://informai.vercel.app/431-request-header-fields-too-large/) | Errors | workaround_verified | 2012-04 | measured | 2026-12-05 |
| [What is the maximum cookie size in a browser?](https://informai.vercel.app/browser-cookie-size-limit/) | Limits | workaround_verified | 2011-04 | measured | 2026-12-05 |
| [How many concurrent HTTP/1.1 connections per host does a browser allow?](https://informai.vercel.app/browser-max-connections-per-host-http1/) | Limits | workaround_verified | long-standing | measured | 2026-12-05 |
| [Chrome 157: Background Fetch now enforces CORS and Local Network Access](https://informai.vercel.app/chrome-157-background-fetch-cors-enforced/) | Errors | breaking_change | 2026-11 | documentation | 2026-12-05 |
| [Chrome "Ask before HTTP" warning on by default: how to stop it for your site](https://informai.vercel.app/chrome-ask-before-http-warning-default/) | Procedures | breaking_change | 2026-09 | documentation | 2026-12-05 |
| [CSS position-visibility: anchors-visible renamed to anchor-visible (Chrome 157)](https://informai.vercel.app/css-anchors-visible-renamed-anchor-visible/) | Version changes | breaking_change | 2026-11 | mixed | 2026-12-05 |
| [TypeError: Failed to fetch dynamically imported module: can import() be retried?](https://informai.vercel.app/failed-to-fetch-dynamically-imported-module-retry/) | Errors | resolved | 2026-10 | measured | 2026-12-05 |
| [Firefox 160 WebTransport: incomingHighWaterMark removed, exportKeyingMaterial changed](https://informai.vercel.app/firefox-160-webtransport-api-changes/) | Version changes | breaking_change | 2026-11 | documentation | 2026-12-05 |
| [What is the maximum delay for setTimeout in JavaScript?](https://informai.vercel.app/settimeout-maximum-delay/) | Limits | workaround_verified | long-standing | measured | 2026-12-05 |

## Machine-readable entry points on the site

- https://informai.vercel.app/llms.txt: index for LLMs
- https://informai.vercel.app/llms-full.txt: every record in one Markdown file
- https://informai.vercel.app/.well-known/ai-resources.json: all machine-readable resources
- Any page as Markdown: append `.md` or send `Accept: text/markdown`

## Citation

Cite the canonical page URL and its `last_verified` date.
