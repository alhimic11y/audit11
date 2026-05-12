# Audit #11 — Universal Pre-Launch SEO — Addendum (post-litewallet.dev)

**Source of additions:** Findings from the 2026-05-10 litewallet.dev pre-launch audit that the original prompt did not cover. Each item below cites the live-crawl signal that surfaced the gap so future audits catch it before deploy.

Merge points are noted as `→ §<section>` against the existing prompt structure (Section 1 cross-stack, Section 2D Apache, Inputs, Verifier, Output).

---

## A. New required Inputs

The prompt currently asks for: repo + dist + GSC. **Add these as required inputs**, because GSC alone misses live-crawl pathology.

→ Add to the **Inputs** section (top of prompt):

| Input | Why it's required | If missing |
|---|---|---|
| **Ahrefs (or any) live crawl, ≤72h old** | GSC reports indexed URLs only; live crawler reports the full HTTP-status distribution (200/301/403/4xx/5xx/0) and surfaces pages GSC has discarded. The litewallet audit found 2 × HTTP 500, 1 × HTTP 0, and 5 × autoindex `?C=...` URLs that GSC did not report. | Block audit; request crawl. |
| **GSC Coverage bucket counts** (not just URLs) | Bucket *counts* tell you whether the issue is systemic or a one-off. 18 URLs in "Redirect error" + 37 in "Discovered – not indexed" pointed straight at CHECK 6 (canonical/served-URL mismatch) before any URL-level inspection. | Block audit. |
| **Brand-name SERP position** (manual SERP check for the bare brand keyword) | Catches the "site is invisible for its own name" failure. litewallet.dev was at position 47 for `litewallet` at audit start — would not have surfaced any other way. | Block audit; run a single manual SERP check. |
| **Organic visibility baseline** (organic keywords ranked, organic traffic) from any third-party tool | Establishes the T+0 baseline so post-deploy progress is measurable. | Note as missing in the report; do not block. |
| **Autoindex probe** (curl one URL with a `?C=N;O=D` query string) | Detects `mod_autoindex` leak that no other tool catches. Apache `Options -Indexes` defaults vary by host. | Run the curl test inline. |

→ Add to the **Live state at audit start** table the prompt produces (currently only built from GSC):

```
HTTP 200, HTTP 301, HTTP 403, HTTP 4xx, HTTP 5xx, HTTP 0 — counts
"Index of /" autoindex exposure — yes/no
Routes serving the homepage <title> — count + list (SPA-fallback signature)
Brand SERP position — integer
Organic keywords / traffic — integers
```

---

## B. Checks added or revised

### CHECK 0 (revision) — Build-time prerender determinism

**Original prompt:** detect SPA-fallback (homepage `<title>` on routes that should have their own).

**Revision:** the SPA-fallback signature can come from **non-deterministic prerender races**, not just from missing-route bugs. Add the following requirements:

- `@prerenderer/rollup-plugin` (or equivalent) **must run serial** — `maxConcurrentRoutes: 1` — on shared/limited hosts.
- `renderAfterTime` **must be ≥ 15s** for React 19 + Helmet (Helmet's microtask flush is observably slower than React 18). 5s is insufficient and produces intermittent collisions. 20s recommended.
- **Two-build determinism test:** build twice in a clean state, diff the prerender output (`dist/**/index.html` excluding asset hashes). Any nonzero diff = race condition; fail the audit.
- Verifier must enumerate every prerendered HTML and assert: `<title>` is not the homepage default unless the route IS the homepage.

→ §1 / replaces or augments CHECK 0.

### CHECK 0.5 (revision) — React 19 + Helmet peer-dep

**Add to the prompt's setup section:**

- If the site is on React 19, `react-helmet-async` is not yet React-19-compatible at peer-dep level. Document that `npm install` requires `--legacy-peer-deps`. Audit fails if the lockfile resolves a Helmet version with React 18 peer that wasn't installed with that flag (build will throw).

→ §1 / new CHECK 0.5 row.

### NEW CHECK 0.6 — Verifier hard-fails on missing or empty prerendered files

**What it catches:** HTTP 500 / HTTP 0 routes in production. The litewallet audit found `/calculator/`, `/ltc-stock/`, and `/features/advanced/` were broken on the live site at audit time. A prerender verifier that checks file *existence and non-emptiness* would have failed the build before deploy.

**Requirement:**
- `scripts/verify-prerender.mjs` (or equivalent) iterates the route SoT (`vite/routes.ts` or equivalent). For each route: file must exist, must be ≥ N bytes (e.g., 2048), must contain a `<title>` and a `<meta name="description">`.
- Any miss = build exit nonzero.

→ §1 / new CHECK 0.6.

### CHECK 5 (revision) — Title uniqueness verifier exempts intentional noindex

**Add:** the verifier must allow `/404` (or any noindex-by-design route) to be excluded from the unique-title and unique-canonical checks. Otherwise the verifier blocks legitimate builds.

→ §1 / append to CHECK 5.

### CHECK 6 (revision) — Canonical-served-URL match: explicit GSC bucket mapping

**Add to the CHECK 6 description:**

> If the audit produces a "Redirect error" GSC bucket of any size, that bucket is almost always CHECK 6 (canonical declared without trailing slash, server adds trailing slash via `mod_dir`/`DirectorySlash`, GSC sees the canonical→served mismatch as a redirect chain). Resolve by making the canonical match the served URL exactly. **This is the single highest-leverage fix on Apache.**

Add a **GSC bucket → root cause** decoder table to the prompt's findings template:

| GSC bucket | Most-common root cause | Audit check |
|---|---|---|
| Redirect error | Canonical without trailing slash on Apache | CHECK 6 |
| Page with redirect | Same as above, plus http→https / www→apex chain | CHECK 6 + A-3 |
| Discovered – currently not indexed | Downstream of Redirect error (Google won't crawl) | CHECK 6 |
| Crawled – not indexed (sitemap-X) | Often cosmetic; verify content quality | (case-by-case) |
| Blocked 403 | `/cgi-bin/` cPanel default | CHECK 10 + A-? |
| Duplicate without user-selected canonical | http://www.* not 301'd to https://apex | A-3 |
| Indexed | OK |  |

→ §1 / extend CHECK 6 + new "GSC Bucket Decoder" subsection.

### CHECK 10 (revision) — robots.txt explicit cPanel/Apache disallows

**Add:** robots.txt must `Disallow: /cgi-bin/` on cPanel hosts (default 403 floods the GSC "Blocked 403" bucket otherwise). Generalize: explicitly disallow any host-default path that returns 403 by default.

→ §1 / append to CHECK 10.

### NEW CHECK 5.5 — Structural sr-only `<h1>` fallback from manifest

**What it catches:** the case where the prerender succeeded but the page lacks a discoverable `<h1>` in the rendered DOM. Without this fallback, the verifier can't distinguish "real page, no h1" from "SPA fallback served instead of real page" — both look the same.

**Requirement:**
- Manifest carries `metadata.h1` for every page.
- Renderer always emits a structural `<h1>` (visually visible OR `sr-only`) sourced from `metadata.h1`.
- Verifier asserts every prerendered page has an `<h1>` in body. Warning, not error, if the page is intentionally h1-less.

→ §1 / new CHECK 5.5.

### NEW CHECK 9.6 — Sitemap-prerender drift impossible by construction

The original prompt has CHECK 9 ("sitemap.xml ↔ prerendered files") and 9.5 ("live sitemap returns 200"). **Add** CHECK 9.6:

- Sitemap **and** prerender **and** verifier all consume the same single source of truth (one routes manifest). Drift is impossible by construction. Hand-maintained `sitemap*.xml` files in `public/` MUST be deleted; their presence is itself a failure.

→ §1 / new CHECK 9.6.

### NEW CHECK 11.6 — IndexNow submitter pre-flights key file

CHECK 11.5 (IndexNow key file naming) exists. **Add:**

- Before submitting URLs, submitter `curl`s `https://<DOMAIN>/<key>.txt`, asserts HTTP 200, and asserts the response body **exactly** equals the key (32-hex). If either fails, abort submission. Indexing endpoints reject mismatched key files and the submitter would otherwise fail silently with 4xx that nobody sees.

→ §1 / new CHECK 11.6.

### NEW CHECK 18 — Brand SERP baseline + 5xx/0 deploy gate

**Add to §1 as the final cross-stack check:**

| # | Check | Pass criterion |
|---|---|---|
| 18a | Brand SERP position (manual check for bare brand) | Any rank in top 100 = note baseline; not blocking pre-launch. <font color="red">Position > 50 post-launch + T+30 = re-audit.</font> |
| 18b | Live crawl HTTP-status distribution | Pre-deploy: count of 5xx + count of 0 = 0 across the whole route set. **Hard gate**. |
| 18c | Autoindex probe | `curl 'https://<DOMAIN>/?C=N;O=D'` does NOT return a directory listing. **Hard gate** if Apache. |

---

## C. Section 2D — Apache (.htaccess) additions

### A-1 (revision) — explicit module list and shared-host verification

**Add to A-1:** the audit must explicitly list each required `mod_*` and instruct the user to confirm with hosting support. On vsys.host (and most cPanel resellers) the modules below are NOT all enabled by default on every plan:

| Required module | Used by |
|---|---|
| `mod_rewrite` | Pretty URL + canonical-host rewrites |
| `mod_headers` | Cache-Control / security headers |
| `mod_expires` | Per-MIME ExpiresByType |
| `mod_deflate` | Gzip on text MIME types |
| `mod_dir` | DirectorySlash / DirectoryIndex |
| `mod_mime` | Type-by-extension fallback |

Each `Header set` / `RewriteEngine On` / `ExpiresByType` block **must** be wrapped in `<IfModule mod_X.c>` so the file does not 500 if a module is absent. Audit fails on any unwrapped directive.

→ §2D / replaces A-1.

### NEW A-6 — Options -Indexes -MultiViews

**Why:** Apache default `Options +Indexes` produces a directory listing at any URL with no DirectoryIndex match; `?C=...` query strings are the giveaway. Ahrefs surfaced 5 such URLs on litewallet.dev.

**Requirement:**
- `.htaccess` contains `Options -Indexes -MultiViews` near the top (inside `<IfModule>` not required for `Options`).
- Verifier curls `https://<DOMAIN>/?C=N;O=D` post-deploy and asserts response is the homepage (or 403), NOT a directory listing.

→ §2D / new A-6.

### NEW A-7 — ErrorDocument 404 file copy step

**What it catches:** ErrorDocument `/404.html` returns the wrong file (or 200 OK with homepage content) when the prerender writes `dist/404/index.html` (directory style) but Apache `ErrorDocument` references `/404.html` (top-level).

**Requirement:**
- Build's `postProcess` step must copy `dist/404/index.html` → `dist/404.html`.
- Verifier asserts the copy exists and that its `<head>` contains `<meta name="robots" content="noindex">`.
- Apache `.htaccess`: `ErrorDocument 404 /404.html`.

→ §2D / new A-7.

---

## D. Verifier baseline — required script behaviours

The original prompt mentions a verifier exists; the addendum makes its behaviour normative. The verifier (e.g. `scripts/verify-prerender.mjs`) **must**:

1. Iterate the route SoT — not glob `dist/`.
2. For each route assert: file exists; size ≥ 2KB; `<title>` present; `<title>` ≠ homepage default (unless route IS homepage); `<link rel="canonical">` present; canonical ends with `/` (Apache) and matches the served URL Apache will produce; `<meta name="description">` present and length 140–160 (or `meta_desc_exempt` flag set in manifest); `<h1>` present (warning only, not error, for legal/news templates); JSON-LD blocks parse; FAQPage blocks have non-empty `mainEntity`.
3. Assert sitemap URL count == prerendered file count == route SoT length (excluding `noindex` routes).
4. Exempt the noindex `/404` route from canonical/title-uniqueness checks but still verify it exists, has noindex meta, and has a copy at `dist/404.html`.
5. Hard-fail (exit 1) on any error; warnings allowed but counted.
6. Output a single-line summary: `OK — N pages, M sitemap URLs, K warnings.` or `FAIL — <reason>`.

→ Add as a new **Verifier requirements** section near the end of the prompt.

---

## E. Output format additions

→ Add to the prompt's required output format:

1. **GSC bucket-by-bucket disposition table** (currently the prompt asks per-check; add per-GSC-bucket).
2. **Live crawl HTTP-status distribution table** (200/301/4xx/5xx/0 counts).
3. **NEW failure modes section** — explicitly: "issues found via live crawl that the prompt did NOT request and the auditor surfaced regardless." This section is the feedback loop that grows the prompt over time.
4. **Open items, not blocking deploy** — separate from PASS/FAIL. Deferred polish goes here.
5. **Targets table** — Today vs T+30 numeric targets per metric (indexed pages, redirect-error bucket size, brand SERP position, total impressions/28d, organic keywords).
6. **Commit log of resolutions** — one line per fix commit, so the audit is reproducible.

---

## F. Anti-pattern note

→ Add to the prompt's anti-patterns:

- **Do not pass an audit on GSC data alone.** GSC reports only what Google chose to crawl/index — a 5xx route absent from the sitemap will not appear in GSC. Always pair GSC with a live crawl.
- **Do not declare CHECK 0 (SPA-fallback) PASS on a single build.** Build twice, diff. Race conditions in prerender are the #1 reason a CHECK 0 PASS regresses post-deploy.
- **Do not let the verifier glob `dist/`.** It must iterate the route SoT. Globbing means a missing file = 0 results found = 0 errors = silent failure.

---

## Change summary

Net additions to audit #11 source:
- 5 new required inputs (live crawl, GSC bucket counts, brand SERP, organic baseline, autoindex probe).
- 6 new checks (0.6, 5.5, 9.6, 11.6, 18a–c).
- 2 revised checks (0, 0.5, 5, 6, 10 — clarifications and stricter pass criteria).
- 1 new Apache check (A-6 autoindex).
- 1 new Apache check (A-7 ErrorDocument 404 copy).
- 1 revised Apache check (A-1 module list).
- Normative verifier behaviour spec.
- Output-format additions: bucket disposition, status distribution, NEW failure modes, open items, targets, commit log.
- Anti-patterns: GSC-only audit, single-build CHECK 0, glob-based verifier.
