# Pre-Launch SEO Audit & Fix — UNIVERSAL TEMPLATE

> **How to use:** Fill in the `{{VARIABLES}}` block below, delete any clearly
> inapplicable conditional sections (marked `[CONDITIONAL: ...]`), then paste
> the whole prompt to Claude. Everything else is stack-agnostic.

This audit catches every failure mode that has historically destroyed sister
projects on launch — from across crypto wallet sites, SaaS landings, and
ecommerce builds. Each check has a known cause documented from real cases.

The single most catastrophic case on record: a SPA shipped without
prerendering, every URL returned the same HTML, Google deduplicated the
entire site to the homepage, and impressions collapsed 91% within 9 days
(dogechain.dev, April 2026). This audit was built to make that impossible
to ship.

---

## {{VARIABLES}} — fill these in before pasting

```
DOMAIN              = example.com                # apex, no scheme, no www
CANONICAL_ORIGIN    = https://example.com        # exact origin Google should index
REPO                = owner/repo-name            # GitHub repo (or "n/a — local only")
BRANCH_NAME         = claude/pre-launch-seo-audit
BRAND_TITLECASE     = Example Brand              # Title Case wordmark
BRAND_TAGLINE       = Short tagline              # used in homepage <title>
SITE_TYPE           = wallet | saas | ecommerce | blog | docs | marketing | other
IS_REBRAND          = yes | no                   # are you taking over an existing brand/domain?
PRIOR_BRAND         = (only if IS_REBRAND=yes)   # the previous owner's brand name
NEW_OWNERSHIP_YEAR  = (only if IS_REBRAND=yes)   # year you took over (drives foundingDate)
```

---

## Setup

Repo: `{{REPO}}`
Develop on branch: `{{BRANCH_NAME}}` (create if missing)

Use the GitHub MCP tools (`mcp__github__*`) for all repo operations. Do not
use `gh` CLI unless MCP is unavailable.

---

## STEP 0 — Detect the stack before doing anything else

Run all of:
- `cat package.json` (read `dependencies`, `devDependencies`, `scripts`)
- `ls -la` at repo root, looking for: `wrangler.jsonc` / `wrangler.toml`,
  `vercel.json`, `netlify.toml`, `next.config.*`, `astro.config.*`,
  `nuxt.config.*`, `svelte.config.*`, `remix.config.*`, `.htaccess`,
  `nginx.conf`, `Dockerfile`, `serverless.yml`, `cloudfront-functions/`,
  `s3-deploy.yml`
- `ls src/routes/ app/ pages/ 2>/dev/null` (router type)
- `ls public/ static/ 2>/dev/null` (look for `_redirects`, `_headers`,
  `robots.txt`, `sitemap.xml`)

Report what you found. Then proceed: use the Section 2 sub-section that
matches the hosting stack. If the stack is exotic (custom Express server,
S3 + CloudFront, Lambda@Edge, etc.), adapt the equivalent rules from the
closest match and tell me what you adapted.

---

# SECTION 1 — Cross-stack checks (run for ANY stack)

## CHECK 0 [CRITICAL] — SPA-fallback hash-collision (the killer bug)

The single most catastrophic SEO failure: a SPA built without route-level
prerendering. Every URL returns the same `index.html` shell, with identical
`<title>` / canonical / `<h1>`. Google sees N URLs serving identical
bodies → deduplicates everything to homepage → drops the rest of the site
from the index.

**Real-world case:** dogechain.dev, April 2026. 25 routes all returned MD5-
identical body. Pre-collapse impressions ~110/day. Post-collapse ~10/day
(-91%). Avg position 30 → 70. Took weeks of fixes + months for recovery.

**Test:**
1. Run a build: `npm run build` (or `bun run build`, `pnpm build`,
   `yarn build` — match the lockfile)
2. Find every prerendered HTML file in the output directory (`dist/`,
   `.output/`, `.next/`, `build/`, `out/`, `dist/static/`, or platform
   equivalent)
3. MD5-hash each file's contents:
   ```bash
   for f in $(find dist -name "*.html"); do
     md5sum "$f"
   done | sort | uniq -c -w 32 | sort -rn | head -10
   ```
4. **HARD FAIL** if any two hashes match
5. Also verify each file has a unique `<title>`

**If only `dist/index.html` exists and no per-route HTML files:** the project
is a SPA without prerendering. **HARD FAIL**. Do not continue other checks
until prerendering is in place. Refer to the right SSG/SSR option for the
framework in play:
- Next.js: `output: 'export'` or app router SSG
- Astro: default static mode
- Nuxt: `nitro.prerender`
- Remix: SSG plugin
- TanStack Start: SSG mode
- Vite + React: `vite-plugin-prerender` or custom prerender script via
  `react-dom/server` + `StaticRouter` + `react-helmet-async`
- Vue 3 + Vite: `vite-plugin-ssr` or VitePress
- SvelteKit: `adapter-static` with `prerender: true`
- Solid Start: SSG mode

## CHECK 0.5 [CRITICAL] — Build-time SPA detection (source check)

Same root cause as CHECK 0, detected at the source level before deploy.

**Test (run on the source repo):**
```bash
# Detect SPA framework
framework=""
grep -q '"react"' package.json && framework="react"
grep -q '"vue"' package.json && framework="vue"
grep -q '"svelte"' package.json && framework="svelte"
grep -q '"solid-js"' package.json && framework="solid"

# Check for ANY prerendering setup
has_ssg=0
[ -f "src/entry-server.tsx" ] && has_ssg=1
[ -f "src/entry-server.ts" ] && has_ssg=1
[ -f "src/entry-server.js" ] && has_ssg=1
[ -f "scripts/prerender.mjs" ] && has_ssg=1
[ -f "scripts/prerender.js" ] && has_ssg=1
grep -q "StaticRouter\|StaticRouterProvider" src/**/*.{ts,tsx,js,jsx} 2>/dev/null && has_ssg=1
[ -f "astro.config.mjs" ] && has_ssg=1
[ -f "next.config.js" ] && has_ssg=1
[ -f "next.config.mjs" ] && has_ssg=1
[ -f "remix.config.js" ] && has_ssg=1
[ -f "nuxt.config.ts" ] && has_ssg=1
[ -f "svelte.config.js" ] && has_ssg=1

if [ -n "$framework" ] && [ $has_ssg -eq 0 ]; then
  echo "CRITICAL FAIL: $framework framework with no SSG/SSR setup"
fi
```

**HARD FAIL** if SPA framework + no SSG indicator. Don't deploy.

If user explicitly chose SPA mode after acknowledging the trade-off, this
check is N/A — but CHECK 0's hash-collision check must still pass.

## CHECK 0.6 [HIGH] — Prerender/SSG script output-path drift

Framework build tooling (Vite/Nitro/Vinxi, Next, etc.) resolves its output
directory from the active **preset/deploy target**, not from a fixed
convention. A first-party prerender/export script that hardcodes a single
assumed path for the built server entry (e.g. `dist/server/index.mjs`)
silently breaks the moment:

- the deploy target/preset changes (e.g. Nitro switches from
  `node-server` to `cloudflare-module`),
- a pinned build-tool dependency bumps a minor/patch version and changes
  its default output convention (common in pre-1.0 tooling — check for
  `-beta`/`-alpha` versions of the bundler/meta-framework in
  `package.json`),
- the lockfile drifts from `package.json`'s declared version and a newer
  release gets installed on a fresh clone.

The build itself succeeds — client and server bundles are emitted
correctly to their new, valid location — but the prerender/export step
throws `missing build output: <path>` even though a working server entry
exists one directory over. This reads as a build failure to whoever runs
it, when it is actually a stale path assumption in first-party tooling,
and it will reproduce on every fresh clone until fixed in source.

**Real-world case:** quantum-qrl.com, 2026-07. `scripts/prerender.mjs`
hardcoded `dist/server/index.mjs` as the only candidate for the built SSR
handler. The project's actual Nitro preset (`cloudflare-module`, the
default from the `@lovable.dev/vite-tanstack-config` wrapper) emits the
handler to `.output/server/index.mjs` instead. `vite build` succeeded
every time; `bun run build:static` failed 100% of the time on a fresh
clone with "missing build output", blocking every attempt at a static
cPanel deploy — even though the fix was one line away.

**Test:**
```bash
# Find hardcoded build-output paths referenced by prerender/export scripts.
grep -rn 'resolve("dist\|resolve('"'"'dist\|"dist/server\|"\.output/server' scripts/*.mjs scripts/*.js 2>/dev/null

# Then actually run the declared build command once and confirm where the
# server entry really landed.
npm run build   # or the project's declared build/build:static command
find . -maxdepth 3 -name "index.mjs" -path "*server*" 2>/dev/null
```

**HARD FAIL** if a prerender/export script references exactly **one**
candidate path for a framework-managed build artifact, with:
- no fallback candidate list, AND
- no read-from-config/manifest option (e.g. Nitro writes
  `.output/nitro.json` describing its own output layout; most bundlers'
  JS build APIs return the resolved `outDir` at build time)

— even if that single path happens to be correct today. It will break on
the next dependency bump or preset change with no application-code change
to blame, and the resulting error message will misdirect debugging toward
"the build is broken" instead of "the prerender script's assumption is
stale."

**Correct solution** — don't hardcode a single path:

1. **Preferred: read the path from the framework's own build manifest**
   at runtime (Nitro's `.output/nitro.json`, or the bundler's build-API
   return value). Tracks preset/version changes automatically, zero
   maintenance.

2. **Acceptable: an explicit fallback candidate list**, tried in priority
   order and reported in full on failure:
   ```js
   const entryCandidates = ["dist/server/index.mjs", ".output/server/index.mjs"];
   const entryPath = entryCandidates.map((p) => resolve(p)).find(existsSync);
   if (!entryPath) {
     throw new Error(
       `missing build output: tried ${entryCandidates.join(", ")} — run the build first`,
     );
   }
   ```
   List every path the target build-tool/preset combination has actually
   emitted historically, not just the current one. When a new preset or
   dependency version introduces yet another location, adding it is a
   one-line fix instead of a confusing, silent failure. (Apply the same
   pattern to every hardcoded build-output path in the script, not just
   the server entry — e.g. this codebase already did it correctly for the
   public-assets copy step, which tried `.output/public`, `dist/client`,
   and `.vinxi/build/client` in a loop.)

3. Whichever approach, **make the failure message list every path
   tried**, not just the first one. `missing build output: tried X, Y, Z`
   tells the next person exactly what to check; `missing build output: X`
   sends them down a path assuming the build itself is broken.

## CHECK 0.7 [HIGH] — Path-separator assumptions in build/verify scripts

Node's `path.join()`/`path.resolve()` return **platform-native** paths:
forward slashes on macOS/Linux, backslashes on Windows. A build or verify
script that then compares one of those paths against a hardcoded
forward-slash string literal — `.endsWith("components/ui/img.tsx")`,
`.includes("src/routes/")`, `path === "dist/static"` — works every time on
the author's machine (and in CI, which is almost always Linux) and fails
every time on a contributor's Windows machine, because the comparison
silently never matches there.

This is easy to miss because the failure mode isn't a crash: the
mismatched exclusion/inclusion just quietly does nothing, so a check meant
to *skip* a specific file instead runs on it (or a check meant to *find*
files under a directory finds none). The script still runs, still prints
`N error(s)`, and looks exactly like a real content bug — nobody's first
instinct is "this is an OS-specific string comparison," so it costs real
debugging time on the affected platform, and zero signal on every other
platform including CI.

**Real-world case:** quantum-qrl.com, 2026-07 (same incident as CHECK
0.6, next bug in the same session). `verify-prerender.mjs` walked
`src/components` and `src/routes` looking for raw `<img>` tags outside the
project's `<Img>` wrapper primitive, with an explicit exclusion for the
primitive's own definition file (which necessarily contains a real `<img>`
— that's what it wraps):
```js
if (full.endsWith("components/ui/img.tsx")) continue;
```
`full` was built with `join(cur, entry.name)`. On Linux (where the script
had only ever been run) this matched fine. On a contributor's Windows
machine, `full` was `...\src\components\ui\img.tsx` — backslashes — so the
`.endsWith()` against a forward-slash literal never matched, the
primitive's own file fell through to the raw-`<img>` check, and
`build:static` failed on a correctly-built site with no code change
required to "fix" the false failure except in the verifier itself.

**Test:**
```bash
# Find path comparisons that assume forward slashes: .endsWith/.includes/
# .startsWith against a literal containing "/", anywhere a Node path API
# (join, resolve, dirname, relative, etc.) feeds the compared value.
grep -rn '\.\(endsWith\|includes\|startsWith\)("[^"]*/' scripts/*.mjs scripts/*.js 2>/dev/null
```
For each match, trace whether the left-hand value came from `path.join`,
`path.resolve`, `import.meta.url`, or any other platform-native path
source. If so, it is a HARD FAIL candidate — confirm by actually running
the script on Windows (or simulate with
`value.split(path.sep).join("/")` mentally) rather than assuming CI-green
means cross-platform-safe.

**HARD FAIL** if any such comparison exists with no normalization step,
regardless of whether it currently passes in CI — CI running on Linux
proves nothing about Windows correctness, and this class of bug is
Windows-only by construction.

**Correct solution:**

1. Normalize before comparing, always, even if every current contributor
   is on Linux:
   ```js
   const normalized = full.split(sep).join("/"); // sep from "node:path"
   if (normalized.endsWith("components/ui/img.tsx")) continue;
   ```
2. Prefer comparing path **segments** over path **strings** where
   possible — e.g. `relative(root, full).split(sep)` gives an array you
   can compare with `.includes("img.tsx")` or `.join("/") === "..."`
   without ever hand-rolling a separator-sensitive string check.
3. If the project has any Windows-using contributors (or ships a
   `build:static`/deploy path documented for Windows, as this one does —
   see CHECK 0.6's case), **actually run the full build+verify pipeline on
   Windows at least once** before trusting a "passes in CI" build script.
   CI-only validation is a blind spot this specific check exists to catch.

## CHECK 5 [HIGH] — Every page has a unique `<title>`

**Test:**
```bash
for url in $(cat dist/sitemap.xml | grep -oP '(?<=<loc>)[^<]+'); do
  title=$(curl -s "$url" | grep -oP '(?<=<title>)[^<]+(?=</title>)')
  echo "$title|$url"
done | sort | uniq -c | sort -rn | head -10
```

Count column should ALL be 1. Any count > 1 = title shared across pages.

## CHECK 6 [HIGH] — Canonical exactly equals `{{CANONICAL_ORIGIN}}<path>`

For each of homepage, top-level pages, and a sample of nested pages:
```bash
curl -s {{CANONICAL_ORIGIN}}/[path] | grep -oP '(?<=<link rel="canonical" href=")[^"]+'
```

Each canonical exactly equals `{{CANONICAL_ORIGIN}}<path>`:
- absolute URL (https://, not relative)
- apex domain (no www) — match `{{DOMAIN}}` exactly
- no trailing slash on non-root pages (homepage = `/`)
- no query strings, no fragments

**File-based-router quirk** (TanStack Router, Next App Router with grouped
layouts, Remix nested routes, SvelteKit `+layout.svelte`): dot-separator or
nested-folder child routes auto-nest under a prefix parent. Both parent and
child `head()` / metadata functions may execute on the child path, so
`<link rel="canonical">` can emit twice. If detected (grep for two canonical
tags in served HTML), the parent route's metadata function MUST short-circuit
when serving as a layout, not a leaf. Pattern (TanStack):

```typescript
head: ({ match, matches }) => {
  if (matches[matches.length - 1].id !== match.id) return {};
  // ...emit head only when this route is the leaf
}
```

Same fix resolves duplicate JSON-LD inheritance (CHECK 12).

## CHECK 7 [HIGH] — No `noindex` on indexable pages

```bash
for url in [each sitemap URL]; do
  curl -s "$url" | grep -i 'name="robots"' | grep -i 'noindex'
done
```

Expected: zero output across all sitemap URLs.

**Acceptable exception:** intentionally noindexed pages (`/thank-you`,
`/search`) MUST also be EXCLUDED from `sitemap.xml`. If a page is noindex
AND in sitemap, that's a contradiction → fix one or the other.

## CHECK 8 [MEDIUM] — Meta descriptions present, unique, 140-160 chars

```bash
for url in [sitemap urls]; do
  desc=$(curl -s "$url" | grep -oP '(?<=<meta name="description" content=")[^"]+')
  echo "${#desc} | $desc | $url"
done
```

Expected: every page has a description (140-160 chars target — Google
truncates at ~155). No description appears more than once.

## CHECK 9 [HIGH] — sitemap.xml ↔ prerendered files (build-time)

```bash
# Every sitemap URL must have a prerendered HTML file
for url in $(cat dist/sitemap.xml | grep -oP '(?<=<loc>)[^<]+'); do
  path=$(echo "$url" | sed "s|{{CANONICAL_ORIGIN}}||")
  [ "$path" = "" ] && path="/"
  file="dist${path%/}/index.html"
  [ "$path" = "/" ] && file="dist/index.html"
  [ -f "$file" ] || echo "MISSING from build: $url"
done

# Every prerendered HTML file must be in sitemap
find dist -name "index.html" | while read f; do
  url="{{CANONICAL_ORIGIN}}${f#dist}"
  url="${url%/index.html}"
  [ "$url" = "{{CANONICAL_ORIGIN}}" ] && url="{{CANONICAL_ORIGIN}}/"
  grep -q "<loc>$url</loc>" dist/sitemap.xml || echo "MISSING from sitemap: $url"
done
```

PASS only if both loops produce zero output.

**Hard rule:** sitemap.xml MUST be generated FROM the same ROUTES source
as the prerender loop. Hand-maintained sitemaps drift silently.

## CHECK 9.5 [HIGH] — Every sitemap URL returns 200 from production (post-deploy)

Build-time check (CHECK 9) doesn't catch problems that surface only after
deploy: file missing from server, partial upload, stale CDN cache serving
old SPA shell, WAF blocking specific paths.

**Real-world case:** dogechain.dev recovery — live sitemap.xml returned
500 because user re-uploaded only `.htaccess` after a fix, leaving stale
state on server. ErrorDocument cascade triggered.

**Test (post-deploy, against live origin):**
```bash
for url in $(curl -s {{CANONICAL_ORIGIN}}/sitemap.xml | grep -oP '(?<=<loc>)[^<]+'); do
  sleep 1.5  # throttle to avoid WAF/Imunify360 IP-block on shared hosts
  response=$(curl -s -o /dev/null -w "%{http_code} %{size_download}" "$url")
  echo "$url → $response"
done
```

Expected: every URL returns "200 [size > 1000]". Body size < 1000 bytes
typically means redirect loop, error page, or empty body.

**Throttling note:** ≥1.5s/req on shared hosts to avoid Imunify360 / WAF
IP-block (typical lockout 10 minutes). Without throttling, full-speed
audit can lock you out of TLS for the duration.

## CHECK 10 [HIGH] — robots.txt allows all AI crawlers

```bash
curl -s {{CANONICAL_ORIGIN}}/robots.txt
```

Required user-agents (each must have `Allow: /`):
- GPTBot
- ChatGPT-User
- PerplexityBot
- ClaudeBot
- anthropic-ai
- CCBot
- Bingbot
- Googlebot

Plus `Sitemap: {{CANONICAL_ORIGIN}}/sitemap.xml` directive.

## CHECK 11 [MEDIUM] — llm.txt + llm-full.txt deployed at root

```bash
curl -I {{CANONICAL_ORIGIN}}/llm.txt       # 200 expected
curl -I {{CANONICAL_ORIGIN}}/llm-full.txt  # 200 expected
```

Both served as `Content-Type: text/plain; charset=utf-8`. AI crawlers
(ChatGPT, Perplexity, Claude, Gemini) prefer fetching these to crawling
all pages.

## CHECK 11.5 [MEDIUM] — IndexNow key file naming

IndexNow spec requires the key verification file be named after the key
itself (e.g., `3a5c93dfb40b4dcabb3fd40f79db3de6.txt`). Generic names like
`indexnow-key.txt` cause Bing and Yandex to silently reject all
submissions — no error, the URLs just never get indexed.

**Real-world case:** dogechain.dev cutover named `indexnow-key.txt`
initially, had to rename to `<key>.txt` format.

**Test:**
```bash
# Find the IndexNow key file
ls public/*.txt 2>/dev/null | grep -E '^public/[a-f0-9]{32}\.txt$'

# Verify file contents = filename (without .txt)
for f in public/[a-f0-9]*.txt; do
  key=$(basename "$f" .txt)
  contents=$(cat "$f" | tr -d '[:space:]')
  [ "$key" = "$contents" ] && echo "OK: $f" || echo "FAIL: $f contents != filename"
done
```

PASS only if file is named after the key AND contents = key (no whitespace,
no quotes, no trailing newline).

## CHECK 12 [HIGH] — JSON-LD valid per page type

Required schemas vary by `SITE_TYPE`:

**Always required:**
- Homepage: `WebSite` + `Organization`
- Every page: `BreadcrumbList`

**By SITE_TYPE:**
- `wallet`: `/download` page → `SoftwareApplication` with `softwareVersion`,
  `operatingSystem`, `applicationCategory: "FinanceApplication"`,
  `offers.price="0"`, `downloadUrl`
- `saas`: `/pricing` or signup page → `SoftwareApplication` or `Service`
  with `offers`
- `ecommerce`: product pages → `Product` with `offers`, `aggregateRating`
- `blog` / `docs`: posts → `Article` (or `HowTo` / `TechArticle`)
- `marketing`: `Service` or `Organization` extended with `hasOfferCatalog`
- `other`: ask user which schemas apply

[CONDITIONAL: SITE_TYPE has FAQ page]
- FAQ page → `FAQPage` with `mainEntity` array of `Question` + `acceptedAnswer`
- Question text MUST match visible H3/heading exactly
- Answer text MUST contain the actual answer copy, not a truncated preview
[/CONDITIONAL]

**Validation:**
```bash
for url in [each page url]; do
  curl -s "$url" | python3 -c "
import sys, json, re
html = sys.stdin.read()
blocks = re.findall(r'<script type=\"application/ld\\+json\">(.+?)</script>', html, re.DOTALL)
for b in blocks:
  try: json.loads(b)
  except Exception as e: print(f'INVALID JSON-LD: {e}')
  "
done
```

Expected: zero parse errors. Skip subtypes that don't apply for this site.

## CHECK 12.5 [HIGH] — Review/AggregateRating author structured

If any page emits `Review` or `AggregateRating` schema, every `author` field
MUST be a structured `Person` or `Organization` object with a non-empty
`name` property. Plain-string authors trigger TWO GSC validation errors:
- Critical: `Missing field 'name' (in 'author')`
- Non-critical: `Invalid object type for field 'author'`

Both silently suppress review snippets in SERPs.

**Real-world case:** myalgowallet.org Review snippets report 2026-05-01
flagged 7 items both errors, all from the same root cause.

```
Wrong:   "author": "John Doe"           ← rejected by Google validators
Wrong:   "author": { "@type": "Person" } ← missing name
Right:   "author": { "@type": "Person", "name": "John Doe" }
Right:   "author": { "@type": "Organization", "name": "Acme Editorial" }
```

Same rule applies anywhere the schema spec accepts `author`:
`Review.author`, `AggregateRating.author`, `Article.author`,
`BlogPosting.author`, `NewsArticle.author`, `HowTo.author`, etc.

If no Review/AggregateRating/Article schema is used anywhere on the site,
mark **N/A**. Do NOT invent fake reviews to satisfy the check.

## CHECK 13 [HIGH] — Organization schema source-of-truth

**Anti-pattern detection:** look for inline `Organization` JSON-LD blocks
across multiple files:
```bash
grep -rl '"@type": "Organization"' src/ | wc -l
```

If the count is > 2, FAIL — the schema WILL drift between files. Real-world
case: dogechain.dev recovery found Organization duplicated across 16 files
with stale `foundingDate` and wrong `sameAs` handle in many of them.

**The fix:** single shared schema constant, e.g., `src/lib/schema.ts`:
```typescript
export const ORGANIZATION_SCHEMA = {
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "{{CANONICAL_ORIGIN}}/#organization",
  "name": "{{BRAND_TITLECASE}}",
  "url": "{{CANONICAL_ORIGIN}}",
  "logo": "{{CANONICAL_ORIGIN}}/logo.png",
  "foundingDate": "[NEW_OWNERSHIP_YEAR or original year]",
  "sameAs": []
};
export const ORGANIZATION_REF = {
  "@id": "{{CANONICAL_ORIGIN}}/#organization"
};
```

Embed full `ORGANIZATION_SCHEMA` ONLY on `/` and `/about`. Every other
place that needs to reference the org (`Article.author`, `Review.author`,
`NewsArticle.publisher`, etc.) uses `ORGANIZATION_REF`.

**Verify the canonical Organization includes:**
- `@id` (stable URL with fragment, used for cross-references)
- `name`, `legalName` (if you have a registered legal entity)
- `url`, `logo`
- `foundingDate`
- `email`, `address`, `contactPoint` (if applicable)
- `sameAs`: only profile URLs the project demonstrably controls (see below)

**`sameAs` rule (HIGH):** contains ONLY profile URLs the project
demonstrably controls (can post to, can verify ownership of).

`[]` is the safe default during entity-conquest scenarios where the team
hasn't yet created or claimed any social accounts. Phase 7 monthly cadence
populates as new accounts get registered.

For greenfield projects with an active team and legit owned GitHub / X /
LinkedIn / etc., those URLs go in sameAs from launch. Do NOT include URLs
from a prior brand owner that you cannot post to — they signal those
accounts are "official" and hand authority to someone else.

ASK ME for the canonical Organization values if not obvious from the repo.
Don't guess `foundingDate`, `address`, or `sameAs` accounts.

## CHECK 14 [MEDIUM] — foundingDate sanity [CONDITIONAL: IS_REBRAND=yes]

Verify `Organization.foundingDate` matches `{{NEW_OWNERSHIP_YEAR}}`, NOT
`{{PRIOR_BRAND}}`'s original founding. Wrong foundingDate links your entity
to the old brand's history (good or bad). Default for fresh launches:
the actual launch year.

## CHECK 15 [HIGH] — Brand wordmark in Title Case sitewide

Inspect NavBar, Footer copyright, breadcrumbs, `og:site_name`. Brand wordmark
MUST be Title Case (`{{BRAND_TITLECASE}}`) on every visible surface.
Lowercase only acceptable in technical contexts (CLI output, code identifiers,
`{{DOMAIN}}` itself).

```bash
# Extract NavBar wordmark
curl -s {{CANONICAL_ORIGIN}}/ | grep -oP '(?<=<a[^>]*nav[^>]*>)[^<]+' | head -3

# Footer
curl -s {{CANONICAL_ORIGIN}}/ | grep -oP '©\s*\d+\s*[^<]+' | head -3

# og:site_name
curl -s {{CANONICAL_ORIGIN}}/ | grep -oP '(?<=og:site_name" content=")[^"]+'
```

PASS only if NavBar wordmark + footer + og:site_name + breadcrumb root
all use Title Case brand spelling.

## CHECK 16 [HIGH] — Title separator follows the standard

Banned characters in titles between brand and tagline/page title:
- Pipe `|` (looks dated)
- Hyphen `-` (looks SEO-spammy)
- Slash `/` (looks like a path)

Required treatment:
- Homepage `<title>`: `{{BRAND_TITLECASE}} — {{BRAND_TAGLINE}}` (em dash with surrounding spaces)
- Inner pages `<title>`: `[Page Title] · {{BRAND_TITLECASE}}` (middle dot with surrounding spaces)
- OG card eyebrow: `[CATEGORY] · [TICKER/IDENTIFIER]` (uppercase, middle dot)
- Footer copyright: `© [year] {{BRAND_TITLECASE}} · [Legal Entity]` (middle dot)

```bash
# Homepage check (em dash expected)
curl -s {{CANONICAL_ORIGIN}}/ | grep -oP '(?<=<title>)[^<]+(?=</title>)'

# Inner pages check (middle dot expected)
for url in [inner page urls]; do
  curl -s "$url" | grep -oP '(?<=<title>)[^<]+(?=</title>)'
done | grep -E ' \| | - | / '
# Above grep should return ZERO matches (banned separators)
```

If inner pages don't follow this, flag as HIGH and let me decide whether
to rewrite — some teams defer this to a content pass.

## CHECK 17 [MEDIUM] — Homepage `<title>` ≤ 60 chars

```bash
title=$(curl -s {{CANONICAL_ORIGIN}}/ | grep -oP '(?<=<title>)[^<]+(?=</title>)')
echo -n "$title" | wc -c
```

Expected: ≤ 60. Google truncates at ~60 chars (580px) in SERPs.

---

# SECTION 2 — Hosting-stack-specific checks

Pick the sub-section that matches what you found in Step 0. Run only that
one. If the stack is mixed (e.g., Vercel hosting an Astro build), run BOTH
the platform sub-section (Vercel) AND any framework-level rules that apply.

If Step 0 surfaced an unfamiliar stack, ASK ME before running Section 2.

## 2A — Cloudflare Workers / Pages

### CFW-1 [HIGH] — `Always Use HTTPS` toggle

`Always Use HTTPS` is a zone-level setting in the Cloudflare dashboard,
NOT in the codebase. There's no way to verify this from the repo. Add a
post-deploy verification curl test:

```bash
curl -I http://{{DOMAIN}}/
# Expected: 301 → {{CANONICAL_ORIGIN}}/
```

Tell me to check the toggle in the dashboard explicitly.

### CFW-2 [HIGH] — www → apex 301 (single hop)

Cloudflare's `_redirects` parser REJECTS absolute-URL sources, so
`https://www.* → https://*` cannot live in `public/_redirects`. Two valid
solutions:

**Option A** — Cloudflare Bulk Redirect rule at zone level (dashboard).

**Option B** — Custom Worker entry that wraps the framework's request
handler with a Host check + 301 emit. With the Cloudflare Vite plugin,
`wrangler.jsonc`'s `main` is read directly (NOT the framework's
`server.entry` config), so changing `main` to a custom server file is the
ONLY way to inject pre-routing logic.

**Verified pattern** from confluxwallet.org launch:
```typescript
// src/server.ts
import { createStartHandler, defaultStreamHandler } from '@tanstack/react-start/server';

export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    if (url.hostname.startsWith('www.')) {
      const apex = url.hostname.replace(/^www\./, '');
      return Response.redirect(`https://${apex}${url.pathname}${url.search}`, 301);
    }
    return createStartHandler(defaultStreamHandler)(request, env, ctx);
  }
};
```

Then `wrangler.jsonc`: `"main": "./src/server.ts"`.

**POST-DEPLOY VERIFY:**
```bash
curl -IL http://www.{{DOMAIN}}/  # exactly 1 Location header (single hop)
```

### CFW-3 [HIGH] — 404 returns real 404 (not 200)

Some assets-mode setups serve `index.html` for any unmatched path with a
200 status. Check `wrangler.jsonc`'s `assets.not_found_handling` — must be:

```json
"assets": {
  "directory": "./dist/static",
  "not_found_handling": "404-page"
}
```

NOT `"single-page-application"` (returns index.html with 200 — soft-404
disaster, infinite junk URLs indexed).

### CFW-4 [MEDIUM] — Headers in `public/_headers`

```
/*.html
  Cache-Control: public, max-age=300, must-revalidate

/*.js
  Cache-Control: public, max-age=31536000, immutable

/*.css
  Cache-Control: public, max-age=31536000, immutable

/*.woff2
  Cache-Control: public, max-age=31536000, immutable

/llm.txt
  Content-Type: text/plain; charset=utf-8

/llm-full.txt
  Content-Type: text/plain; charset=utf-8
```

### CFW-5 [MEDIUM] — `_redirects` for relative paths only

If `public/_redirects` exists, all source paths must be relative (start
with `/`), never absolute URLs. Common mistake silently rejected at deploy:

```
# Wrong (silently rejected)
https://old.example.com/page    /new-page    301

# Right
/old-path                        /new-path    301
```

### CFW-6 [LOW] — `wrangler.jsonc` sanity

- `name`, `compatibility_date` set
- `assets.directory` points at the build output
- `assets.binding` set if Worker reads asset manifest
- `main` points at the custom server entry (only if you went with Option B
  in CFW-2)

## 2B — Vercel

### V-1 [HIGH] — `vercel.json` redirects, not framework-level middleware

If you need www→apex or http→https redirects, prefer `redirects` in
`vercel.json` (or domain-level config in dashboard) over framework
middleware — middleware adds an extra hop and runs on every request.

```json
{
  "redirects": [
    {
      "source": "/(.*)",
      "has": [{ "type": "host", "value": "www.{{DOMAIN}}" }],
      "destination": "{{CANONICAL_ORIGIN}}/$1",
      "permanent": true
    }
  ]
}
```

Verify single-hop:
```bash
curl -IL http://www.{{DOMAIN}}/  # exactly 1 Location header
```

### V-2 [HIGH] — No accidental Edge Middleware on static routes

Edge Middleware on `matcher: '/(.*)'` will execute on every prerendered
HTML request, defeating CDN caching. Check `middleware.ts`:

```typescript
export const config = {
  matcher: [
    // Exclude prerendered paths
    '/((?!_next/static|_next/image|favicon.ico|.*\\.html).*)'
  ]
};
```

### V-3 [HIGH] — `output` mode matches intent

Next.js: confirm `next.config.js` has the right `output` mode.
- `'export'` → full SSG (every page prerendered to HTML at build time)
- default + `generateStaticParams` on dynamic routes → hybrid SSG/SSR
- `'standalone'` → only if hosting the Node server elsewhere

A SPA-style project with no static export config will SSR every request
and may serve identical metadata if the data layer isn't wired correctly.

### V-4 [MEDIUM] — Trailing slash policy consistent

`vercel.json` `trailingSlash` must match canonicals emitted by the
framework. Mismatch → infinite redirect loops or canonical-vs-rendered-URL
disagreements.

### V-5 [MEDIUM] — `headers` for cache + content-type

```json
{
  "headers": [
    {
      "source": "/(.*\\.html)",
      "headers": [
        { "key": "Cache-Control", "value": "public, s-maxage=300, stale-while-revalidate=86400" }
      ]
    },
    {
      "source": "/(.*\\.(js|css|woff2|png|jpg|svg))",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    }
  ]
}
```

## 2C — Netlify

### N-1 [HIGH] — `_redirects` order + force flag

Netlify processes `_redirects` top-down; first match wins. The www→apex
rule MUST come before any catch-all SPA fallback (`/*  /index.html  200`),
or it'll never match. Use `301!` (force flag) so it overrides matching files:

```
# www → apex (single hop)
https://www.{{DOMAIN}}/*    {{CANONICAL_ORIGIN}}/:splat   301!

# Then anything else
/*    /index.html    200    # ← only if intentional SPA fallback (see N-2)
```

### N-2 [HIGH] — SPA fallback is a soft-404 trap

A line like `/*  /index.html  200` is the Netlify equivalent of the
soft-404 disaster (CFW-3, NG-1, S3-1). If the project is prerendered, you
should NOT have this line — only a 404 fallback:

```
/*    /404.html    404
```

### N-3 [MEDIUM] — `_headers` cache rules

Same rules as CFW-4. Netlify honors `public/_headers` identically.

### N-4 [LOW] — `netlify.toml` build command + publish dir

```toml
[build]
  command = "npm run build"
  publish = "dist"
```

Verify `[build]` block: `command` runs the prerender step, `publish`
points at the right output directory.

## 2D — Apache (.htaccess)

### A-1 [HIGH] — Required modules loaded

`mod_rewrite`, `mod_headers`, `mod_expires`, `mod_deflate` must be enabled
on the host. Missing `mod_headers` → entire `.htaccess` 500s on every
request. Verify with the host or with `apachectl -M` if you have shell
access.

ALL `Header set`, `ExpiresByType`, `FilesMatch`, `RewriteEngine On`
directives MUST be wrapped in `<IfModule>` guards. Otherwise an unguarded
directive 500s on every matching file when the module is missing.

```bash
# Find directive lines NOT inside an IfModule block
for directive in "Header set" "ExpiresByType" "FilesMatch" "RewriteEngine On"; do
  awk -v d="$directive" '
    /<IfModule/ {in_block=1}
    /<\/IfModule>/ {in_block=0}
    $0 ~ d && !in_block {print NR": "$0}
  ' public/.htaccess
done
```

Expected: zero output (every directive wrapped).

### A-2 [HIGH] — Pretty-URL rewrite preserves directories

A common bug: pretty-URL rewrite uses `RewriteCond %{REQUEST_FILENAME} !-d`
to skip directories. But in prerendered output, `/about/` IS a directory
containing `index.html`. With `!-d` alone, requests for `/about` (no
trailing slash) get 403.

**Real-world case:** dogechain.dev recovery — live `/about` returned 403
after first deploy despite passing all build-time checks.

The rewrite's qualifier MUST be:
```apache
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI}/index.html -f
```

NOT:
```apache
RewriteCond %{REQUEST_FILENAME} !-d
```

The first asks "is there an `index.html` inside the directory at this URI?"
which works for both directory-style and file-style prerender output.

`DirectorySlash Off` is also required to stop Apache's default
auto-301-to-trailing-slash behavior — otherwise `/about → /about/` 301s
contradict no-trailing-slash canonicals.

### A-3 [HIGH] — http→https + www→apex in single hop

Rule ordering matters: `www→apex` MUST appear BEFORE `http→https`.
Wrong order causes `http://www.{{DOMAIN}}/` to redirect twice (→ `https://www.`
→ `https://`), wasting crawl budget.

```apache
# Order: www→apex FIRST
RewriteCond %{HTTP_HOST} ^www\.(.+)$ [NC]
RewriteRule ^(.*)$ https://%1/$1 [R=301,L]

# Then http→https
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}/$1 [R=301,L]
```

Verify single-hop:
```bash
curl -IL http://www.{{DOMAIN}}/  # exactly 1 Location header
```

### A-4 [MEDIUM] — ExpiresByType + Cache-Control

```apache
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType text/html "access plus 5 minutes"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType application/javascript "access plus 1 year"
  ExpiresByType text/css "access plus 1 year"
  ExpiresByType font/woff2 "access plus 1 year"
</IfModule>
```

### A-5 [LOW] — Custom 404 returns 404 status

```apache
ErrorDocument 404 /404.html
```

NOT `ErrorDocument 404 /index.html` — that masks every 404 as a 200
(soft-404 disaster).

## 2E — Nginx

### NG-1 [HIGH] — `try_files` order

```nginx
location / {
    try_files $uri $uri/ /index.html =404;
}
```

The `=404` at the end is critical. Without it, missing routes serve
`/index.html` with status 200 (soft-404 trap).

### NG-2 [HIGH] — `server_name` + `return 301` for www→apex

Use a separate `server` block for `www.{{DOMAIN}}`:

```nginx
server {
    listen 443 ssl http2;
    server_name www.{{DOMAIN}};
    return 301 {{CANONICAL_ORIGIN}}$request_uri;
}
```

Never use `rewrite`, never proxied. Verify single-hop:
```bash
curl -IL http://www.{{DOMAIN}}/
```

### NG-3 [MEDIUM] — `expires` + `add_header` for cache

```nginx
location ~* \.html$ {
    expires 5m;
    add_header Cache-Control "public, must-revalidate";
}

location ~* \.(js|css|woff2|png|jpg|svg)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

### NG-4 [LOW] — gzip/brotli enabled for HTML, JSON, JS, CSS, SVG

```nginx
gzip on;
gzip_types text/html text/css application/javascript application/json image/svg+xml;
```

## 2F — Static S3 + CloudFront

### S3-1 [HIGH] — Custom error response 403→404 (NOT 200)

S3 returns 403 for missing objects. CloudFront's "Custom Error Response"
must map 403 → `/404.html` with response code **404**, not 200:

```
Error Code:        403
Response Page:     /404.html
HTTP Response:     404 Not Found
```

NOT `200 OK` — that's the same soft-404 trap as CFW-3 / N-2 / NG-1.

### S3-2 [HIGH] — No SPA fallback to `/index.html` with 200

Same soft-404 trap as CFW-3.

### S3-3 [HIGH] — www→apex via Route53 alias OR CloudFront function

Don't use S3 redirect rules — they don't preserve path on the redirect.
Use a CloudFront Function on viewer-request that emits the 301:

```javascript
function handler(event) {
  const host = event.request.headers.host.value;
  if (host.startsWith('www.')) {
    const apex = host.replace(/^www\./, '');
    return {
      statusCode: 301,
      statusDescription: 'Moved Permanently',
      headers: { location: { value: `https://${apex}${event.request.uri}` } }
    };
  }
  return event.request;
}
```

### S3-4 [MEDIUM] — Cache-Control set per-object at upload time

S3 doesn't have a `_headers` equivalent — set `Cache-Control` as object
metadata during deploy:

```bash
# HTML files: short cache
aws s3 sync dist/ s3://bucket/ \
  --exclude "*" --include "*.html" \
  --cache-control "public, max-age=300, must-revalidate"

# Hashed assets: 1-year immutable
aws s3 sync dist/ s3://bucket/ \
  --exclude "*.html" \
  --cache-control "public, max-age=31536000, immutable"
```

## 2G — Generic Node server / custom

If the site runs a custom Node/Bun/Deno server (Express, Fastify, Hono,
etc.), check:

- **HTTPS termination + www→apex handled at the edge** (load balancer,
  reverse proxy) before hitting the app — single hop.
- **Static asset cache headers set explicitly**, not relying on framework
  defaults.
- **A real 404 handler:**
  ```javascript
  app.use((_req, res) => res.status(404).sendFile('404.html'));
  ```
  NOT a catch-all that returns 200.
- **HTML responses include `Vary: Accept-Encoding` header.**

---

# SECTION 3 — Approach

1. **Check out / create the `{{BRANCH_NAME}}` branch.**

2. **Run Step 0 (stack detection). Report findings.**

3. **Run the build.** If it fails, fix it before any audit work.

4. **Run CHECK 0 first.** If it fails (SPA-fallback bug present), don't
   bother with any other check until prerendering is added. Report back
   with a fix plan and let me confirm before implementing the SSG layer.

5. **Run all other Section 1 checks + the matching Section 2 sub-section.**
   Report PASS / FAIL / N/A with concrete evidence (file paths, line
   numbers, regex match counts, file hashes).

6. **For every HIGH fail, propose a specific fix.** Don't fix yet — I'll
   approve fixes before you implement them, since some are content
   decisions (foundingDate, sameAs accounts, title rewrites).

7. **Once I approve, implement fixes, rebuild, re-run audit.** Repeat until:
   - All HIGH checks PASS or are N/A
   - Verifier script (added in step 8) passes

8. **Add `scripts/verify-prerender.mjs`** (or the framework's equivalent
   post-build hook) — a dependency-free Node script that fails the build
   on:
   - Hash collisions across prerendered HTML files (SPA-fallback bug)
   - Duplicate `<title>` strings
   - Canonical mismatch against the file's path
   - Missing `<h1>` on any non-homepage page
   - Missing/invalid JSON-LD where required
   - Sitemap drift (sitemap URL set ≠ prerendered file set)
   - Missing infrastructure files: `robots.txt`, `sitemap.xml`,
     `llm.txt`, `llm-full.txt`, IndexNow `<key>.txt`

   Wire it as the last step of `npm run build` (or `package.json`
   `build:static` / `prepack` / framework equivalent).

9. **Commit with descriptive messages.** Push to `{{BRANCH_NAME}}`. Do
   NOT open a PR until I ask.

10. **Final report:** a checklist of every check + status, with the
    commits that resolved each fail. Suitable for pasting into a
    deploy-readiness handoff doc.

---

# SECTION 4 — Information I need from you (ASK before implementing)

If the audit surfaces these, ASK ME before guessing:

- **Canonical Organization values:**
  - Legal entity name + `foundingDate`
  - Email, postal address (if any)
  - Owned `sameAs` profiles — only ones the team controls
- **Stale handles in code:** whether `@some-handle` accounts found in
  existing code are actually the project's, or stale references that
  should be removed
- **CHECK 16 strictness:** whether to enforce strict
  `[Page] · {{BRAND_TITLECASE}}` format on all inner pages now, or defer
  to a later content pass (some teams don't want to re-roll ranking
  signals mid-launch)
- **Production URL:** confirm `{{DOMAIN}}` is correct (vs `.com` /
  `.io` / `.app` variants you might also own)
- **Stack mismatch:** if Step 0 surfaced an unfamiliar stack, confirm
  which Section 2 sub-section to apply

[CONDITIONAL: IS_REBRAND=yes]
- Confirm `{{NEW_OWNERSHIP_YEAR}}` is the correct foundingDate, NOT
  `{{PRIOR_BRAND}}`'s original year
- Provide a list of social profiles `{{PRIOR_BRAND}}` controlled so I
  can scrub them from any inherited code
- Confirm IP / trademark situation — `{{PRIOR_BRAND}}` legally
  abandoned, license obtained, or assumed-risk takeover
[/CONDITIONAL]

---

# SECTION 5 — Constraints

- **Read-only inspection during the audit phase.** Don't modify code
  until I approve fixes.
- **Don't add dependencies unless absolutely needed.** Most fixes can
  be done with what's already in the project.
- **Don't open a PR.** Push to the branch and report back.
- **Prefer editing existing files.** New files only for genuinely new
  artifacts (e.g., `scripts/verify-prerender.mjs`, `src/lib/schema.ts`,
  a custom server entry).
- **If anything in this prompt contradicts what you find in the repo**
  (different stack, different framework, etc.), STOP and tell me before
  proceeding.
- **Throttle live audit requests to ≥1.5s/req on shared hosts** to avoid
  WAF / Imunify360 IP-block (10-minute lockouts typical without
  throttling).
- **Don't keep clicking "Validate Fix" in GSC.** Each click resets the
  validation timer. Wait 3-14 days between cycles.

---

# SECTION 6 — Failure-mode reference table

These are the failure modes the audit prevents. Severity column:
**H** = HIGH (blocks launch), **M** = MEDIUM (degrades launch), **L** = LOW (polish).

| Sev | Check | Failure mode |
|---|---|---|
| H | 0 / 0.5 | SPA-fallback bug — every URL serves identical HTML, Google dedups to homepage |
| H | 0.6 | Prerender script hardcodes one build-output path → false "build failed" the moment the bundler preset/version changes it |
| H | 0.7 | Verify/build script compares a Node path against a forward-slash literal → exclusion/match silently never fires on Windows |
| H | 5 | Title cannibalization — many pages share one title |
| H | 6 | Canonical mismatch with rendered URL → "Alternate page" GSC errors |
| H | 6 (nested-route variant) | Parent + child both emit canonical → duplicate canonicals on child URLs |
| H | 7 | Staging `noindex` shipped to prod |
| M | 8 | Description duplication or 140-160 char band violation |
| H | 9 | Sitemap drift from ROUTES → "Submitted URL not found" |
| H | 9.5 | sitemap.xml file missing/corrupted on server post-deploy |
| H | 10 | AI traffic blocked silently |
| M | 11 | Missing `llm.txt` / `llm-full.txt` |
| M | 11.5 | IndexNow file misnamed → silent rejection by Bing/Yandex |
| H | 12 | Required schema types missing → no rich results |
| H | 12.5 | `Review.author` as plain string → review snippets suppressed |
| H | 13 | Organization schema duplicated across files (drift inevitable) |
| H | 13 | `sameAs` claims old-brand profiles (rebrand only) |
| M | 14 | `foundingDate` inherits old brand's history (rebrand only) |
| H | 15 | Lowercase wordmark hurts SERP recognition |
| H | 16 | Mixed title separators look generic-template / banned chars |
| M | 17 | Homepage title > 60 chars truncates in SERPs |
| H | A-1 | Apache: required modules not loaded → 500 on every request |
| H | A-2 | Apache: pretty-URL rewrite blocks directories → every prerendered route 403s |
| H | A-3 | Apache: www→apex via 2 redirect hops, wastes crawl budget |
| H | A-5 | Apache: `ErrorDocument` masks 404 as 200 |
| H | CFW-1 | Cloudflare: `Always Use HTTPS` toggle off → multi-version indexing |
| H | CFW-2 | Cloudflare: www→apex impossible in `_redirects`, needs Worker |
| H | CFW-3 | Cloudflare: `not_found_handling: "single-page-application"` → soft-404 disaster |
| H | V-1 | Vercel: middleware-based redirects add hops |
| H | V-3 | Vercel: wrong `output` mode disables SSG |
| H | N-1 | Netlify: `_redirects` rule order means www→apex never matches |
| H | N-2 | Netlify: SPA fallback `200` on `/*` → soft-404 disaster |
| H | NG-1 | Nginx: missing `=404` in `try_files` → soft-404 disaster |
| H | S3-1 | S3+CloudFront: error response code 200 on missing objects → soft-404 |

---

# SECTION 7 — Real-world cases referenced in this audit

| Site | Date | Issue | Check it surfaces |
|---|---|---|---|
| dogechain.dev | April 2026 | SPA-fallback bug, 91% impressions collapse, position 30→70 | CHECK 0, 0.5 |
| quantum-qrl.com | 2026-07 | `prerender.mjs` hardcoded `dist/server/index.mjs`; actual Nitro preset (`cloudflare-module`) emitted `.output/server/index.mjs` — `build:static` failed 100% of the time on a fresh clone despite a successful build | CHECK 0.6 |
| quantum-qrl.com | 2026-07 | `verify-prerender.mjs` excluded `components/ui/img.tsx` via `.endsWith("components/ui/img.tsx")` against a `path.join()` result — matched on Linux, silently failed on Windows, primitive's own file tripped its own raw-`<img>` check | CHECK 0.7 |
| dogechain.dev | April 2026 | Live `/about` 403 — pretty-URL `!-d` guard bug | A-2 |
| dogechain.dev | April 2026 | Live `http://www.` 2-hop redirect chain | A-3, CFW-2, V-1, N-1, NG-2, S3-3 |
| dogechain.dev | April 2026 | Live `sitemap.xml` 500 — partial upload | CHECK 9.5 |
| dogechain.dev | April 2026 | Organization schema duplicated across 16 files | CHECK 13 |
| dogechain.dev | April 2026 | IndexNow file named `indexnow-key.txt` | CHECK 11.5 |
| myalgowallet.org | 2026-05-01 | 7 review snippets failed `author` schema | CHECK 12.5 |
| samourai-wallet.io | 2026-04 | 42 pages share one `<title>` | CHECK 5 |
| samourai-wallet.io | 2026-04 | 5 pages submitted to GSC marked `noindex` | CHECK 7 |
| samourai-wallet.io | 2026-04 | 7 pages exposed `?C=D;O=A` directory-index URLs | (Apache `Options -Indexes`) |
| confluxwallet.org | 2026-04 | NavBar wordmark `conflux wallet` lowercase | CHECK 15 |
| confluxwallet.org | 2026-04 | Title separator `|` instead of em dash / middle dot | CHECK 16 |
| engramwallet.com | 2026-04 | "Redirect error" + "Alternative page with proper canonical" — DirectorySlash | A-2, CHECK 6 |

Every HIGH check on the list maps to a concrete failure observed in the
portfolio. If these had been in the audit prompt before April 2026, none
of those incidents would have happened.

---

**Begin by confirming the stack (Step 0), then run CHECK 0. Don't modify
anything until I approve fixes.**
