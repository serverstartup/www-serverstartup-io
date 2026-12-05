# Contributing

This document is the complete operating manual for working on the site:
local setup, conventions, the quality bar, and how a change travels from
branch to production. It serves two audiences — the team, and anyone who has
followed a link from *Deconstruyendo* and wants to understand (or challenge)
how we work.

## Where development happens

Here. [serverstartup/www-serverstartup-io](https://github.com/serverstartup/www-serverstartup-io)
is the working repository and the public one — the same repository, not a copy
of it. Branches, pull requests, issues and CI logs are all in the open.

There were three repositories until #428 and now there is one. The public
mirror this document used to describe — a second repo fed by `mirror.yml` on
every push to `main` — is archived, and so is the third. #435 deleted the
workflow and the sync script; the mirror itself is now read-only, kept for the
links that already point at it rather than for anything it still does. What you
are reading is no longer a selection: it is the thing itself, conversations
included.

- **You are on the team**: branch here, open a PR here.
- **You are an outside reader**: issues are welcome, and so is mail —
  [ventas@serverstartup.io](mailto:ventas@serverstartup.io) reaches the people
  who wrote the code. **Pull requests from forks are not accepted** (#434), and
  the reason belongs in the open like everything else here: one of the gates
  checks every tracked file against a list of client names that must not appear
  in public, and GitHub does not hand repository secrets to a workflow run
  started from a fork. That gate would answer "nobody can currently tell" —
  which is deliberately not "clean" — on a contribution nobody could scan. So
  workflow runs on fork pull requests require approval and are not approved.
  Fork the repository and read it, run it, take it apart; that is what a public
  repository is for. Tell us what you would do differently by mail or in an
  issue, and it gets implemented here, where the gate can see it.

## Local setup

Prerequisites: Node 22 (what CI runs) and npm.

```bash
npm install
npm run dev             # astro dev at :4321, admin at /_emdash/admin
```

The first boot creates a local D1 database (Wrangler's emulator) and runs the
CMS migrations. To load the real content, seed it — **with the dev server
down**; seeding while it runs corrupts the full-text-search tables. The seed is
`seed/seed.json`, which `npm run dev` and `npm test` compose first from the
frozen `seed/base.json` plus every patch in `seed/patches/`; compose it by hand
after pulling new patches:

```bash
node scripts/content-patch.mjs compose
D1_DB=$(find .wrangler -name "*.sqlite" -path "*/d1/*" -not -name "metadata.sqlite")
npx emdash seed seed/seed.json -d "$D1_DB"
```

Clean rebuild after schema changes: `scripts/preview.sh [PORT] reseed`. It stops
the server, wipes `.wrangler` and `data.db`, boots once so EmDash creates the
database, seeds it, and boots again — the seeder skips entries that already
exist, so a new patch needs this, not a plain reseed.

Two local gotchas worth knowing before they cost you an hour:

- `npx wrangler dev` needs a prior `npx astro build` — the Cloudflare adapter
  generates the wrangler config during the build.
- If you have built with `CLOUDFLARE_ENV=preview` at some point, you may have
  two local sqlite files; the seed recipe above targets whichever exists, so
  after switching environments, rebuild with the default env first.
- If pages redirect to `/404` from a server that looks perfectly healthy, the
  seed went into the wrong database — `npx emdash seed` writes to `./data.db`
  by default, and the dev server reads Wrangler's D1 emulator. Ask the database
  which one has the content:

  ```bash
  sqlite3 "$D1_DB" "SELECT slug, title FROM ec_pages;"
  ```

  An empty result means the seed landed somewhere else. Re-run it with the
  `-d "$D1_DB"` above.

## Branches, commits, pull requests

- **Never commit to `main`.** Every change, however small, goes through a
  branch and a PR.
- Branch names: `<type>/<issue>-<slug>` — real examples:
  `feat/155-design-system`, `ci/192-quality-gates`, `docs/204-public-readme`.
- Commits: conventional style with a scope when it helps —
  `feat(design): …`, `ci: …`, `content(seo): …`. The subject says what
  changed; the body says why and what was verified.
- One issue = one branch = one PR. PRs are squash-merged (the practice since
  August 2026; older history carries true merges); the squash subject keeps
  the PR number.
- A PR is mergeable when the quality gates are green and the description
  states what was verified, not just what was edited.

## Content changes

The architecture is UI-first, content-driven: templates carry layout and CSS,
the CMS carries every word.

- **Content ownership has two phases.** Before launch, the seed was the
  source of truth: a clean rebuild reproduced the whole site.
  `seed/content/**.md` is an *input* to the seed, not an alternative to it:
  editing only the markdown changes nothing on the site. Read
  `seed/content/README.md` before touching it (#500). The site went live on
  2026-10-25, and from then on the production database holds the content.
  EmDash never re-applies a seed to a live database. Its rule is that
  "existing data is never overwritten". Re-seeding production is a
  destructive, opt-in operation in the production deploy workflow.
- **A text change is a content patch, and nothing else** (#662, #697): a dated
  file in `seed/patches/`. The base, `seed/base.json`, is frozen — a test pins
  its bytes — and `seed/seed.json` is generated from it plus every patch, so
  the preview, local dev and a fresh install all match production, and two
  branches that change text add two files instead of colliding in one. The
  convention, the commands and how the patches reach production are in
  [`seed/patches/README.md`](seed/patches/README.md). Do not edit text in the
  production admin. A patch on that same value refuses to write rather than
  overwrite the edit. An edit to any other field goes unnoticed, never reaches
  the repository, and is lost on the next rebuild from the seed. Templates,
  schema and code keep flowing through PRs as before.
- **No text in templates.** UI strings come from CMS widgets (`t()` /
  `labels.get()`), contact data from site settings (`getSiteSettings()`),
  body copy from PortableText. If you are typing a Spanish or English word
  inside a `.astro` file, stop.
- **i18n has hard rules**: every Spanish route has an English equivalent (the
  language switcher does a clean prefix swap); internal links on English
  pages carry the `/en/` prefix; dates format with `Astro.currentLocale`,
  never a hardcoded locale. English content is a re-expression of the
  Spanish, not a translation.
- **Client confidentiality**: public copy names no customers. A CI guard
  enforces the policy; anonymous references ("a retail chain") and aggregates
  are fine. When in doubt, leave the name out.
- **Voice**: the house style is documented internally and enforced in
  review — concrete, falsifiable, no exclamation marks, no filler. First
  drafts may be agent-written; nothing publishes without a human signature.

## Code changes

- **Design tokens** live in `src/styles/` and are documented in
  [`docs/design-system.md`](docs/design-system.md). No per-page style
  duplication — ES and EN pages are thin wrappers around shared components.
- **CSP constraint (the expensive one)**: the middleware sends
  `script-src 'self'` with no hashes and no `unsafe-inline`. Vite is
  configured to never inline scripts (`assetsInlineLimit: 0` in
  `astro.config.mjs`); keep it that way, and never add inline *executable*
  scripts (JSON-LD data blocks are fine — the browser does not execute
  them, so the CSP does not apply). An inlined executable script is not an
  error you will see — the browser blocks it silently and a feature just
  stops working.
- **Type-safety patterns that D1 and Astro impose**: SQLite stores booleans
  as `0`/`1` — use `Boolean(x)`, never `=== true`; PortableText blocks need
  an `any[]` cast when iterated; no `.toSorted()` (the base tsconfig lacks
  ES2023) — use `[...arr].sort()`.
- **Caching**: every page that queries CMS content calls
  `Astro.cache.set(cacheHint)`. The cache provider is configured at launch
  (until then the call is a harmless no-op) — but the convention holds now,
  because a page missing its hint will serve stale content after a CMS
  publish the moment the provider exists.

## The quality bar

CI enforces all of this on every PR; run it locally first. Everything is
reproducible with the scripts in [`scripts/`](scripts/):

The order is the order CI runs them in. **`Secrets` is the one gate with no local
command** — it is a GitHub Action over the full history, so it cannot be reproduced
from a working tree; everything else runs here first. The browser gates use the
Chrome that `npm ci` installs, except **Engines**, which needs WebKit too:
`npx playwright install --with-deps webkit chromium-headless-shell`. CI does not install
them: it runs that job inside `mcr.microsoft.com/playwright:v<version>-noble`, whose tag
must equal the `playwright` pin in `package.json` (`tests/unit/playwright-image.test.ts`
fails otherwise, so a Playwright bump moves both).

Every gate that reads the seed reads `seed/seed.json`, which is generated (#697). After pulling
new patches, run `node scripts/content-patch.mjs compose` before running one of them by hand.
`npm test`, `npm run dev`, any Astro command and `dev-ci-run.py` compose on their own.

The documentation detectors and `dev-ci-run.py` are not in this repository: they live once in
[`serverstartup/serverstartup-github-common`](https://github.com/serverstartup/serverstartup-github-common),
and CI calls its action pinned by commit (the `docs` job). To run them here, clone it beside this
repository, at the commit `ci.yml` pins (`git -C ../serverstartup-github-common switch --detach <that commit>`),
then `python3 ../serverstartup-github-common/scripts/dev-ci-run.py` from this repository's root. A fix to a
script is made in the rules repository and published there; here only the pin moves, by a pull request.

| Gate | Local command | Target |
| :--- | :--- | :--- |
| Secrets | — (gitleaks Action, CI only) | no leaks, full history |
| Documentation detectors | `python3 ../serverstartup-github-common/scripts/doc-check.py --repo .` | the how-to, Mermaid and timeless detectors find nothing, each after finding its own planted defect |
| Citability | `python3 scripts/ci-check-citability.py` | no name outside the policy, in any tracked file — needs the `FORBIDDEN_NAMES` secret |
| Types | `npm run typecheck` | 0 errors, 0 warnings |
| Seed schema | `npx emdash seed seed/seed.json --validate` | valid |
| CMS text | `python3 scripts/ci-check-cms-text.py` | labels resolve in both locales; 0 hardcoded copy |
| Copy voice | `python3 scripts/ci-check-copy-voice.py` | the voice rules a pattern can decide, read from `seed.json`: no spaced em dash in Spanish copy, at most one «X: Y» heading per page and one Spanish «X, no Y» contrast, none of the listed AI words, no «¡» |
| Locale parity | `python3 scripts/ci-check-locale-parity.py` | a field filled in one locale is filled in both |
| Cited files | `python3 scripts/ci-check-cited-files.py` | every repository file the site cites is tracked |
| Design tokens | `python3 scripts/ci-check-design-tokens.py` | colour, radius, shadow, width and on-scale spacing declared only in `theme.css` |
| CSS budget | `python3 scripts/ci-check-css-budget.py` | CSS source within the budget `docs/design-system.md` states, and the figure printed beside it current |
| Cache hints | `python3 scripts/ci-check-cache-hints.py` | `cache.set()` only where it reaches the headers |
| Unit tests | `npm test` | every suite in `tests/unit/` |
| Build | `npm run build` | completes |
| Seeded boot | `scripts/ci-local-stack.sh 8787` | homepage 200 from seeds alone |
| HTML | `html-validate` over the rendered routes | 0 problems |
| Rendered copy | `node scripts/copy-baseline.mjs verify --base-url http://localhost:8787` | every seed route matches its baseline; an element declaring `data-volatile` (the radar's visitor echo, its event feed) is dropped before the page is read, because copy that differs by visitor or by the clock is not copy |
| Headers | `scripts/ci-check-headers.sh http://localhost:8787` | full suite present |
| Image URLs | `python3 scripts/ci-check-image-hrefs.py http://localhost:8787` | every `/_image` href is a path — an absolute one cannot work on Workers (#407) — and every transform names a quality, or the binding encodes near-losslessly (#409) |
| Team copy | `python3 scripts/ci-check-team-copy.py http://localhost:8787` | the site describes the team and never counts it: no numeral before a word for people, no "team of N" / "we are N", in text, attributes (meta, alt, aria-label) or JSON-LD (#575) |
| `var()` | `node scripts/ci-check-var-resolves.mjs http://localhost:8787` | every `var()` resolves; the template-fed ones carry a fallback |
| Layout | `node scripts/ci-check-layout.mjs http://localhost:8787` | rows stay equal, ROWs draw no box, no copy printed twice, the footer holds its line and measure |
| Hero frames | `node scripts/ci-check-hero-frames.mjs http://localhost:8787` | no per-pixel effect re-run per frame; the steady frame under the long-task line |
| Accessibility | `node scripts/ci-check-a11y.mjs http://localhost:8787` | axe sample, keyboard traversal, focus trap, WCAG 2.1.4, reflow at 320px |
| Engines | `node scripts/ci-check-engines.mjs http://localhost:8787` | WebKit (iPhone, Desktop Safari) and Chromium (Pixel 7), reduced motion included |
| Lighthouse | `lighthouserc.json` assertions | perf ≥ 95; a11y, BP, SEO = 100 |

Not a PR gate, but the same family:

| Post-deploy | `scripts/verify-deploy.sh <base-url>` | 20 routes + headers + W3C Nu, all green |

Going live on the real domain is a separate, ordered procedure with a rollback
per step: [`docs/production-cutover.md`](docs/production-cutover.md) (#162).

Two habits that keep these gates meaningful:

- TypeScript stays pinned to 5.x — `astro check` has no working API on
  TS 7 and TS 6 misreports inference errors. Do not "upgrade" it in passing.
- If you add a check, prove it can fail (run it against something broken)
  before trusting its green.

## From merge to production

```
PR → quality gates green → squash merge to main
                              │ automatic (workflow_run)
                              ▼
              deploy-preview: build → refresh preview
              content from seeds → deploy → verify-deploy
                              │ a maintainer verifies the preview
                              ▼
              deploy-production: manual dispatch ONLY
              (rebuild of the verified commit → deploy → verify-deploy)
```

Merging deploys nothing to production. The manual dispatch is the approval
gate, and the same 20-route verification battery runs after both deploys.
One nuance worth knowing: preview always rebuilds its content from seeds (a
stable fixture for verifying code and template changes); production content,
once the site is live, is CMS-managed and never overwritten by a deploy.
Details, including why preview and production cannot share a build artifact:
[`docs/architecture.md`](docs/architecture.md) §10.2.

## Security issues

Report privately first — [SECURITY.md](SECURITY.md) and
[`/.well-known/security.txt`](https://serverstartup.io/.well-known/security.txt).
Please do not open public issues with working exploits.

## Conduct

Small team, short version: argue about the work, not the person; show
evidence; assume competence. The same critical honesty we ask of our tools we
ask of each other.
