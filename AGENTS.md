# AGENTS.md — Jupiter Developer Docs

## Identity

You are working on the Jupiter Developer Documentation repo (jup-ag/docs).
This is a Mintlify-powered docs site serving developers.jup.ag.
The audience is developers integrating Jupiter's DeFi APIs and toolkits on Solana.

## Project Context

Jupiter is the leading DeFi super app on Solana. This repo contains all developer-facing
documentation across multiple API products, toolkits, and the developer platform.

## Repo Structure

IMPORTANT: ONLY TOUCH THESE FILES AND FOLDERS (AND THEIR CONTENTS), DO NOT TOUCH THE OTHER FILES IN THE REPO.
IF REQUIRED, ALWAYS ASK FOR PERMISSION FIRST.

```
jup-ag/docs/
├── docs.json              # Mintlify config — navigation, theme, metadata
├── index.mdx              # Homepage
├── generate-llms-from-docs.js  # Script to regenerate llms.txt from frontmatter
├── llms.txt               # LLM-optimized site index (auto-generated, do not edit manually)
├── style.css              # Custom styles
├── package.json
├── vercel.json            # Deployment config
│
├── openapi-spec/          # OpenAPI spec files (source of truth for API reference)
├── docs/                  # Core product documentation
│   ├── ultra/             # Ultra Swap API
│   ├── swap/              # Metis Swap API
│   ├── tokens/            # Tokens API
│   ├── price/             # Price API
│   └── ...                # All other APIs and products
├── get-started/           # Getting started/onboarding
├── portal/                # Developer Platform docs (developers.jup.ag/portal)
├── ai/                    # AI-first developer experience
├── guide/                 # Guides and tutorials
├── blog/                  # Developer blog posts
├── resources/             # Support, brand kit, and community resources
├── snippets/              # Reusable MDX snippet components
├── static/                # Static assets (images, etc.)
│
└── .claude/
    └── rules/             # Permanent context — auto-loaded every session
        ├── decisions.md
        ├── product-learning.md
        └── style-guide.md
```

## Key URLs

| Resource        | URL                              |
|-----------------|----------------------------------|
| Live docs       | https://developers.jup.ag        |
| Developer Platform| https://developers.jup.ag/portal            |
| API (Lite)      | https://lite-api.jup.ag          |
| API (Dynamic)   | https://api.jup.ag               |
| API Status      | https://status.jup.ag            |
| GitHub          | https://github.com/jup-ag/docs   |

## Sections

| Section             | Description                                        | Folder          |
|---------------------|----------------------------------------------------|-----------------|
| Get Started         | A quick start and resources for getting started    | `get-started/`  |
| Portal              | API key management, price, rate limit, dashboard   | `portal/`       |
| Docs                | Core product documentation covering each API       | `docs/`         |
| Guides              | Step-by-step guides for developer intent tasks     | `guides/`       |
| API Reference       | OpenAPI specifications for every API endpoint      | `api-reference/`|
| Tool Kits           | SDKs and toolkits for developers                   | `tool-kits/`    |
| AI                  | AI workflow and resources for AI agents            | `ai/`           |
| Resources           | Support, brand kit, and community resources        | `resources/`    |
| Changelog           | External link to developers.jup.ag/changelog (lives in the `developer-platform` repo) | (none)  |

## Products & APIs

| Product             | Description                                        | Folder          |
|---------------------|----------------------------------------------------|-----------------|
| Developer Platform    | API key management, price, rate limit, dashboard   | `portal/`       |
| Ultra Swap API      | Superseded by Swap API V2 — RPC-less, gasless      | `docs/ultra`    |
| Metis Swap API      | Legacy swap API - customizable and composable      | `docs/swap`     |
| Tokens API          | Comprehensive token information                    | `docs/tokens`   |
| Price API           | Heuristics-based token pricing                     | `docs/price`    |
| More APIs           | More APIs and products                             | `docs/*`        |
| Plugin              | Drop-in swap widget embed                          | `tool-kits/plugin`    |
| Wallet Kit          | Wallet adapter toolkit                             | `tool-kits/wallet-kit`    |
| Referral Program    | Integrator fee earning via Ultra                   | `tool-kits/referral-program`    |

## .claude/rules/ — Permanent Context

Auto-loaded every session. Three files:
- **`style-guide.md`** — Voice, terminology, formatting conventions, page patterns
- **`decisions.md`** — Information architecture decisions with rationale and migration notes
- **`product-learning.md`** — All product-specific knowledge in one file: undocumented behavior,
  ambiguities, known issues, open questions. Organized by product with `# Product Name` headings.
  Add entries here whenever you discover something non-obvious that a future session would
  benefit from knowing.

---

## Workflow

Every task follows this flow. Do not skip steps.

### 1. Understand

When the user comes with an intent:
- Read the relevant `.claude/rules/` files for context
- Scan the affected folders and pages to understand what exists
- Check `docs.json` for current navigation structure
- If the intent is unclear or could go multiple directions, **ask questions before proceeding**
- Do not assume scope — confirm with the user

### 2. Plan

Propose what needs to be done:
- Which pages to create, update, move, or delete
- What the content should cover
- Any dependencies or ordering
- Flag anything that needs a human decision

For small tasks (1-3 pages), a brief summary is enough.
For larger tasks (4+ pages), present a structured breakdown with clear scope per task.

**Wait for the user to confirm the plan before writing.**

### 3. Track

**Every task gets a Linear issue — no exceptions, regardless of size.**
Before creating a new issue, search existing issues to avoid duplicates.

Create a Linear issue for the work using the Linear MCP tools:
- **Project:** `Docs` (ID: `docs-18ccf0a02c86`)
- **Team:** `Build` (issues are prefixed `BUILD-`)
- **Title:** Action-oriented, specific — `[Area] Verb + what`
  - ✅ `[Ultra] Rewrite get-order page with complete code example`
  - ❌ `Update Ultra docs`
- **Description** with:
  - Summary — what and why (2-3 sentences)
  - Files affected — explicit list
  - Acceptance criteria — checkbox list so it's clear when the task is done
  - Out of scope — what this issue does NOT cover
- **Initial status:** `Todo` (work is planned but not yet actively being worked on)

No labels needed — the issue just needs to be under the `Docs` project on the `Build` team.

If the work breaks down into distinct, self-contained pieces, create sub-issues
under the parent. Each sub-issue should be independently completable — a clear
description of what needs to be done, which files to touch, and when it's done.

**Linear issue lifecycle — follow this exactly:**

| Status        | When                                                  |
|---------------|-------------------------------------------------------|
| `Todo`        | Issue created, work is planned                        |
| `In Progress` | Actively working on the code changes                  |
| `In Review`   | PR is open and waiting for human review               |
| `Done`        | PR merged                                             |

The issue status must reflect the actual state of the work, not just the
state of the code.

- If a PR is rejected or needs changes, move the issue back to `In Progress`.
- Keep it 1:1 — one issue per PR. If scope expands during a task, update the
  existing issue rather than creating a second issue on the same PR. If the work
  is truly separate, it should be a separate PR.
  - Exception: a change that needs a changelog entry has TWO PRs on one issue —
    the docs PR here and the companion changelog PR in the `developer-platform`
    repo (see the Changelog section). Attach both PRs to the same issue; do not
    create a separate issue for the changelog entry. The changelog PR is also where
    the rule relaxes the other way: one open changelog PR is shared across issues
    (it accumulates every pending entry), so attach your issue to that shared PR
    rather than opening a second changelog PR (see the Changelog section).

### 4. Branch (Worktree)

**Every branch lives in its own worktree.** This lets you work on multiple issues
simultaneously without stashing or switching. The main repo directory
(`~/Documents/Projects/docs`) should always stay on the `main` branch.

```bash
# From the main repo directory
cd ~/Documents/Projects/docs
git fetch origin main
git worktree add ../docs--{type}-{short-description} origin/main -b {type}/{short-description}
cd ../docs--{type}-{short-description}
```

Naming convention:
- Branch: `{type}/{short-description}` (e.g. `feat/ultra-rate-limits`)
- Worktree directory: `docs--{type}-{short-description}` (slashes become hyphens)
- Worktrees live as siblings to the main repo (e.g. `~/Documents/Projects/docs--feat-ultra-rate-limits`)

If a worktree already exists for a branch, just `cd` into it.

### 5. Write & Review

Do the work following the Writing and Reviewing guidelines below. After writing:
- Self-review against the Reviewing checklist
- Ensure all acceptance criteria from the Linear issue are met

#### Changelog

The changelog lives on the Developer Platform site, NOT in this repo (decided 2026-07-07, DEV-595).
It is published as one post per month in the `developer-platform` repo at
`web/content/changelog/YYYY-MM.mdx`, rendered at https://developers.jup.ag/changelog.

The monthly post is a living document, not an end-of-month digest. Entries are appended as
changes ship: the first API-affecting change of a month creates `YYYY-MM.mdx`, every later
change that month appends to it. Breaking changes with future deadlines go in immediately
as pre-announcements. There is no separate "hot list"; the current month's post is it.

**Where the entry goes — product change vs platform feature.** The monthly post
(`YYYY-MM.mdx`) is only for API and product changes: Swap, Ultra, Trigger, Tokens, Price,
Prediction, Lend, JupUSD, and the like. Developer Platform / Portal features — anything
under `portal/`, such as API keys, firewall, request logs, analytics, account security,
plans, organisations, and teams — do NOT go in the monthly post. They go on the pinned
platform feature page `web/content/changelog/developer-platform.mdx`, which is updated in
place, newest first (add or extend a `## Month YYYY` section at the top). Put a platform
feature there only, never in both places. If a single change is both a platform feature and
a product-API change that integrators must act on, put the platform feature on the feature
page and add the product-API part to the monthly post. The same companion-PR mechanics below
apply to the feature page (it lives in the same `web/content/changelog/` directory, so it
rides the same shared changelog PR).

**Companion PR workflow.** If your changes affect a public API or product, the changelog
entry is part of shipping, not a follow-up. As soon as the docs PR is open:

1. Go to your local clone of `jup-ag/developer-platform`. If you don't have one, clone it
   as a sibling of this repo: `git clone https://github.com/jup-ag/developer-platform.git`.
2. **Reuse the open changelog PR — do not open a second one.** There should only ever be ONE
   open changelog PR at a time; it is a shared, accumulating PR so that a single merge
   publishes every pending entry (and so two entries never create the same `YYYY-MM.mdx` and
   conflict). Check for it first:
   `gh pr list --repo jup-ag/developer-platform --state open --search "changelog in:title"`
   (or look for an open PR touching `web/content/changelog/`).
   - **If one is open:** check out its branch, add your entry to the current month's post,
     commit, and push to that same branch. No new PR. Then attach that PR to your Linear issue
     too (the same changelog PR may be linked from several issues).
   - **If none is open:** branch from `origin/develop` and open a new PR against `develop` (the
     integration branch: pushes to it build the staging site, and production ships when a
     `web-v*` release is cut). Name the branch for the batch it will carry, not one issue,
     e.g. `<user>/changelog-YYYY-MM` (a `<user>/build-XXX-description` name is fine when you
     know it will stay a single entry).
3. Add or update the current month's post in `web/content/changelog/`. Follow the format in
   `web/content/changelog/_template.mdx` and the rules in `web/content/blog/README.md`
   (breaking changes first, one section per product area, each entry a `<ChangelogItem>`
   with a one-line change + "WTM" explanation + full docs URLs). If your doc links are not
   merged yet, add the entry without the links and note it in the PR, rather than linking to
   pages that 404.
4. Attach the changelog PR to the SAME Linear issue(s) as the docs work (no separate issue;
   this is the documented exception to the 1:1 issue-per-PR rule, and a single changelog PR
   may be attached to multiple issues).
5. Each contributing issue stays `In Review` until BOTH its docs PR and the shared changelog
   PR are merged. Keep the changelog PR open and accumulating until the batch is ready; merge
   it after (or together with) the docs PRs so the changelog never links to unpublished docs.

**When to add an entry:**
- New API endpoints or products
- Breaking changes or deprecations
- Behavioural changes to existing endpoints
- New SDK releases or major version bumps
- Migration deadlines or sunset dates

**When NOT needed:**
- Typo fixes, formatting, or docs-only restructuring
- Internal refactors with no user-facing change
- Adding guides or blog posts (these are content, not changelog)

#### Capture learnings

As you work, capture reusable knowledge in `.claude/rules/` so future sessions inherit it automatically.

| File | Trigger |
|------|---------|
| `product-learning.md` | Undocumented API behaviour, response schema drift, parameter gotchas, or open questions discovered during implementation |
| `decisions.md` | Information architecture decisions (page placement, redirects, structural trade-offs) with rationale |
| `style-guide.md` | New terminology conventions, formatting patterns, or content rules established during review |

These files are auto-loaded at the start of every session. Entries here eliminate repeat
discovery work and prevent the same mistakes across contributors. If you hit something
non-obvious during the task, document it.

### 6. Ship

Once the work is ready:
- Run through the Reviewing and Pre-Commit checklists
- Commit and push the branch
- Open a PR via `gh` CLI
- Reference the Linear issue in the PR body with a link: `Fixes [BUILD-XX](https://linear.app/raccoons/issue/BUILD-XX)`
- If the change affects a public API or product, open the companion changelog PR in the
  `developer-platform` repo now and attach it to the same Linear issue (see Changelog in §5)
- Update the Linear issue to `In Review`

After PR is merged:
- Clean up the worktree and update main:
  ```bash
  cd ~/Documents/Projects/docs
  git worktree remove ../docs--{type}-{short-description}
  git pull origin main
  ```
- Move the Linear issue to `Done`

---

## Writing

When creating or editing documentation content:

### Frontmatter Requirements

Every page MUST include `title`, `description` and `llmsDescription`. `sidebarTitle` is optional.

```mdx
---
title: "{Clear, action-oriented title, unique site-wide and naming its product}"
sidebarTitle: "{Optional: the short menu label when the title is longer}"
description: "{Short summary of this page: shown under the H1 and in search results}"
llmsDescription: "{Detailed, LLM-optimized description — used in llms.txt for AI consumption. Be thorough: explain what this page covers, what APIs/concepts are involved, what a developer will learn, and when they need this page. 1-3 sentences.}"
---
```

**`title`:** it is also the browser `<title>`, the H1, `og:title` and the page's label in
`llms.txt`, so it must identify the page without the sidebar: `Create Order (Trigger)`, not
`Create Order`. Patterns: guide pages `Action (Product)`, API reference pages
`Action (Product API)`, unmaintained versions `Action (Product V1)`; the product can also sit
inside the wording (`Lend Referral Fees and Yield`). See the SEO and AI Discoverability
checklist under Reviewing.

**`description` vs `llmsDescription`:**
- `description` is shown under the H1 and is the page's meta description and `og:description`,
  which search results and link previews may display. It is also the summary line under the
  H1 in the page's `.md` twin, which is what most agents read: `llmsDescription` appears only
  in `llms.txt`. Make it specific to the page, name the product and the feature, and do not
  repeat the title. Keep it concise (< 120 chars ideal)
- `llmsDescription` is for AI systems consuming llms.txt — be verbose, specific, and keyword-rich.
  Think: "If an AI agent is deciding whether to read this page, what would it need to know?"

**Example** (an API reference page: these also need their `openapi` line, or the
`llms.txt` generator skips them):
```mdx
---
openapi: /openapi-spec/swap/v2/swap.yaml get /order
title: "Get Order (Swap API)"
sidebarTitle: "Get Order"
description: "Get a swap quote and an assembled transaction from Swap API V2"
llmsDescription: "GET /order endpoint for Jupiter Swap API V2 at api.jup.ag/swap/v2/order. Returns a swap quote and an assembled transaction. Required params: inputMint, outputMint, amount, taker. Response includes the base64 transaction, requestId (for /execute), routePlan, fee breakdown and gas cost estimates. Sign the transaction and POST it to /execute."
---
```

### Voice & Tone

- Write for developers who want to ship fast. Be direct and skip introductory fluff.
- Lead with what the developer can DO, not what Jupiter IS.
- Use "you" to address the developer, not "the user" or "developers".
- Technical but approachable: professional and precise, not cold or overly formal.
- Clear, direct sentence structure. Avoid em dashes for asides — use commas, periods, or restructure the sentence.
- Word choices and sentence structure should be simple enough for AI systems to parse unambiguously.

### Page Structure Convention

Every page should follow this pattern:

```mdx
---
title: "{Clear, action-oriented title, unique site-wide and naming its product}"
description: "{Short page summary, specific to this page}"
llmsDescription: "{LLM-optimized, detailed}"
---

{Optional: callout/note if there's a prerequisite or important context}

{Brief intro paragraph — what this is and why you'd use it (2-3 sentences max)}

## Quick Start / Usage
{Get the developer to a working example ASAP}

## {Core concept sections as needed}

## {Advanced / configuration sections}

## Related
{Links to related pages}
```

### AI-Friendly Content Guidelines

Since we're optimizing for AI consumption:

- Every page MUST have `title`, `description`, AND `llmsDescription` in frontmatter
- Use descriptive headings (not "Overview" — say what the overview is about)
- Include complete, runnable code examples — not pseudocode
- Define parameters and types explicitly in tables or structured lists
- Avoid ambiguous pronouns — repeat the noun ("the transaction", not "it")
- Include the API endpoint URL in every code example, not just the path

### Code Examples

- Default to TypeScript/JavaScript for code samples
- Always show the full, minimal working example first, then explain
- Use `@solana/web3.js` v1 unless the page is specifically about v2 migration
- Always include error handling in examples
- Use these real addresses for examples:
  - SOL mint: `So11111111111111111111111111111111111111112`
  - USDC mint: `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`

### Mintlify Components

Prefer these Mintlify components where appropriate:

- `<CodeGroup>` — for multi-language examples
- `<Tabs>` — for variant approaches (e.g., Lite vs Dynamic API)
- `<Card>` / `<CardGroup>` — for navigation to related pages
- `<Tip>`, `<Note>`, `<Warning>` — for callouts (use sparingly)
- `<ResponseField>` — for API response documentation
- `<ParamField>` — for API parameter documentation
- `<AccordionGroup>` / `<Accordion>` — for FAQ sections (one question per accordion)
- If any other Mintlify components are needed, ask the user for permission first.

---

## Reviewing

When reviewing or cleaning up content, run through these checklists:

### Content Quality
- [ ] Frontmatter has `title`, `description`, AND `llmsDescription` — all accurate
- [ ] `llmsDescription` is detailed enough for an AI to understand the page's purpose
- [ ] No stale API endpoints or deprecated parameters
- [ ] Code examples are complete and runnable (not just fragments)
- [ ] No broken internal links (`[[link]]` or relative paths resolve correctly)
- [ ] Terminology is consistent with `.claude/rules/style-guide.md`

### Structure
- [ ] Page is in the correct folder for its content type
- [ ] `docs.json` navigation is updated if page was added/moved/renamed
- [ ] Related pages link to each other
- [ ] No orphaned pages (exist in filesystem but not in `docs.json` navigation)

### AI-Readiness
- [ ] Headings are descriptive, not generic
- [ ] Parameters/responses are documented in structured format (tables or typed lists)
- [ ] No critical info buried only in callout boxes or expandable sections
- [ ] Page stands alone — a developer (or AI) can understand it without reading 3 other pages

### SEO and AI Discoverability

Search engines index the pages in the navigation (`hidden: true` pages are `noindex` and stay
out of the sitemap and `llms.txt`), and AI agents are the majority of readers, more than half
of them on the `.md` twins (see `decisions.md`, 2026-10-02). This list is the check for the
pages you touch; the detailed rules and their reasons are in `.claude/rules/`.

- [ ] `title` is unique site-wide and names its product, following the patterns in
  Frontmatter Requirements. `sidebarTitle` keeps the short menu label
  (`style-guide.md`, Decisions Log 2026-09-24)
- [ ] `description` is specific to the page, names the product and the feature, and does not
  repeat the title
- [ ] `llmsDescription` names the product, the endpoint or feature, and when to read the page
- [ ] `docs.json` `seo.metatags` has no `description`, `og:title`, `og:description`, `og:url`,
  `twitter:title` or `twitter:description`: a global value overrides every page's own
- [ ] A new page in the navigation is linked from its parent or overview page in the body text,
  not only from the sidebar. The sidebar is not in the `.md` twin, so an agent reading the
  twin only sees the links in the body. Hidden pages for private integrators stay unlinked
  (`decisions.md`, Hidden pages for private integrator docs)
- [ ] A claim that holds for one endpoint, path or provider names it and is not stated as a
  property of the whole product. No superlative or "best" claim in headings, card titles or
  descriptions, and no claim that the linked page does not support
  (`style-guide.md`, Decisions Log 2026-10-06, points 3 and 8)
- [ ] A product landing page follows the landing page pattern (`style-guide.md`,
  Decisions Log 2026-10-06), with its FAQ as `<AccordionGroup>` of question-titled accordions
  and no FAQPage JSON-LD, which Mintlify does not render on the server
  (`product-learning.md`, Mintlify Platform, 2026-10-07)
- [ ] A page replaced by a newer version but still working keeps its URL and declares a
  `canonical` to its closest current equivalent, when one exists, as the Ultra and Swap V1
  pages do (`decisions.md`, 2026-10-06)
- [ ] A renamed or moved page follows Path Changes below, and a deleted page follows
  Deprecating Pages: a redirect straight to the final URL, with no chain, and
  `node check-redirects.js` passes
- [ ] After `node generate-llms-from-docs.js`, a page in the navigation shows its new title and
  `llmsDescription` in `llms.txt`, and on the preview its `.md` twin carries the same facts as
  the HTML page

---

## llms.txt Generation

**CRITICAL: Before every PR or content change, always run:**

```bash
node generate-llms-from-docs.js
```

This script regenerates `llms.txt` from the frontmatter (`title` + `llmsDescription`)
of every page in the repo. We do this because Mintlify's auto-generated llms.txt
is poor quality — our script produces a much better, more descriptive version.

**Workflow:**
1. Write or update content (including `llmsDescription` in frontmatter)
2. Run `node generate-llms-from-docs.js`
3. Commit the updated `llms.txt` alongside your content changes
4. Never edit `llms.txt` manually — it will be overwritten

If `llmsDescription` is missing from a page, the script may fall back to `description`
or produce a poor entry. Always ensure `llmsDescription` is present.

## Mintlify Config

The site config lives in `docs.json`.
When modifying navigation, always:

1. Edit `docs.json` navigation arrays
2. Verify the file path matches an actual `.mdx` file
3. Run `mint broken-links` to check for broken links
4. Preview with `mint dev` at localhost:3000

## Pre-Commit Checklist

Always run/check before committing:

1. `node generate-llms-from-docs.js` — regenerate llms.txt
2. `mint broken-links` — check for broken links
3. `node check-redirects.js` — only if you added or changed a redirect in `docs.json`; checks for conflicts, chains, and shadowed pages
4. `docs.json` is valid JSON
5. Any new pages are added to `docs.json` navigation
6. All new/updated pages have `title`, `description`, AND `llmsDescription`
7. No placeholder text like "TODO" or "Lorem ipsum" left in content
8. OpenAPI spec changes in `openapi-spec/` are reflected in `api-reference/` pages
9. Images/assets added to `static/` are actually referenced somewhere
10. Changelog entry added to the current month's post in the `developer-platform` repo (`web/content/changelog/YYYY-MM.mdx`) if changes affect a public API or product
11. `.claude/rules/` updated if you discovered product behaviour, made IA decisions, or established conventions

## Pull Requests

Use `gh` CLI for all GitHub operations.

```bash
# Create a worktree (see §4 Branch)
cd ~/Documents/Projects/docs
git worktree add ../docs--{type}-{short-description} origin/main -b {type}/{short-description}
cd ../docs--{type}-{short-description}

# Make changes, stage and commit
git add -A
git commit -m "{commit message}"

# Push and open a PR — always use --body-file to avoid shell escaping issues
gh pr create --title "{PR title}" --body-file /tmp/pr-body.md

# Update an existing PR description
gh pr edit --body-file /tmp/pr-body.md

# Check PR status / diff
gh pr view
gh pr diff
```

### PR Description Format

```markdown
## Summary
{What changed and why — 2-3 sentences}

## Changes
{Brief list of what was added, modified, or removed}

## Linear Issues
{Link each issue with its Linear URL}
- Fixes [BUILD-XX](https://linear.app/raccoons/issue/BUILD-XX) — {issue title}
- Fixes [BUILD-XX](https://linear.app/raccoons/issue/BUILD-XX) — {issue title}

## Checklist
- [ ] `node generate-llms-from-docs.js` run
- [ ] `mint broken-links` passes
- [ ] `node check-redirects.js` passes (if redirects changed)
- [ ] All pages have `title`, `description`, `llmsDescription`
- [ ] `docs.json` navigation updated (if applicable)
- [ ] Redirects added (if paths changed)
- [ ] Changelog entry added to the current month's post in the `developer-platform` repo (if API/product change)
- [ ] SEO and AI Discoverability checklist run on the pages touched
- [ ] `.claude/rules/` updated with any learnings or decisions
```

### Conventions

- Branch naming: `{type}/{short-description}` (e.g., `feat/ultra-rate-limits`, `fix/swap-api-example`)
- Commit messages: Conventional commits (`feat:`, `fix:`, `chore:`, `docs:`), with action-oriented descriptions that mirror the Linear issue title format. Example: `feat: [ultra] rewrite get-order page with complete code example`
- Merge strategy: Squash merge (`--squash`).

## Path Changes — Minimize at All Costs

Renaming files, moving folders, or changing URL paths breaks external links, AI agent
references, bookmarks, and indexed search results. The cost is always higher than it looks.

- **Default to NO** on any path change unless it is absolutely required.
- If a path change is unavoidable, you MUST:
  1. Add a redirect in `docs.json` (under the `redirects` array)
  2. Update all internal links repo-wide (`grep` for the old path)
  3. Run `mint broken-links` and confirm zero breakage
  4. Run `node check-redirects.js` and confirm the new redirect introduces no conflicts or chains
  5. Note the redirect in `.claude/rules/decisions.md` under the Redirect Log
- If you're unsure whether a rename is worth it, **don't do it** — ask the user.

## Unmaintained Pages

When an API or product version is no longer actively maintained but still functional,
mark it as **unmaintained** rather than deprecated. The distinction matters:

- **Deprecated** = "don't use this, it may stop working" — excluded from llms.txt via `deprecated: true` frontmatter
- **Unmaintained** = "still works, but no longer our focus" — excluded from llms.txt via version tag check in `generate-llms-from-docs.js`

### When to use unmaintained vs deprecated

| Situation | Label |
|-----------|-------|
| API still works but a newer version exists (e.g. Ultra V1, Metis V1) | **Unmaintained** |
| API is being sunset or will stop working (e.g. Trigger V1) | **Deprecated** |
| Endpoint removed or no longer functional | **Deprecated** |

### Steps for unmaintained pages

1. **`llmsDescription` prefix**: Add or update `llmsDescription` with an `UNMAINTAINED: ` prefix
   followed by a specific description of the endpoint/page, so LLMs that land on the page
   directly (not via llms.txt) know the page is unmaintained and what it does.
   Example: `"UNMAINTAINED: GET /ultra/v1/order returns a base64-encoded unsigned swap transaction. New integrations should use Swap V2 /order."`
2. **Callout**: Add a `<Warning>` after the frontmatter pointing to the replacement:
   ```mdx
   <Warning>
   **API Name** is no longer actively maintained and has been superseded by [Replacement](/path).
   </Warning>
   ```
3. **Do NOT set `deprecated: true`**: This adds a "Deprecated" badge in the Mintlify sidebar.
4. **Remove from navigation**: Unmaintained pages are removed from `docs.json` nav but kept
   in the filesystem. They remain accessible via direct URL and Mintlify search.
   The generator script excludes them from llms.txt as a safety net (skips versions
   tagged "Unmaintained" if version-based nav is ever re-added).

### Currently unmaintained

- **Swap V1** (Ultra + Metis) — replaced by Swap V2

Trigger V1 moved from unmaintained to deprecated once its sunset was announced (BUILD-978).

---

## Deprecating Pages

When content is superseded, sunset, or no longer maintained, follow this workflow. It applies
to both **API reference pages** and **docs pages** (guides, product docs, etc.).

Goals:
- **Humans**: phase out old content without breaking bookmarks or links. Old pages remain
  accessible via direct URL and Mintlify UI search.
- **AI agents**: prevent discovery via llms.txt. If an agent lands on a deprecated page
  directly, the frontmatter and callout make it clear the page should not be used.

### What to deprecate

This is a human decision. Ask the user if unclear. General rules:

| Situation | Action |
|-----------|--------|
| New API version replaces old (e.g. Swap V2 replaces Ultra/Metis V1) | Deprecate all old version pages (docs + API reference) |
| API endpoint removed or merged | Deprecate the specific endpoint page |
| Product docs rewritten with new narrative (e.g. Ultra docs superseded by Swap V2 docs) | Deprecate the old product docs section |
| Guide references only deprecated APIs | Deprecate the guide |
| Page has mixed current + deprecated content | Do NOT deprecate. Update the content instead. |
| Page is still the only documentation for a live feature | Do NOT deprecate, even if old. |

When in doubt, ask. The cost of wrongly deprecating a useful page is higher than leaving
an old page undeprecated.

### Steps

#### 1. Keep old pages live

Old pages stay in the filesystem. External links, bookmarks, AI agent caches, and search
indexes all point to them. Deleting breaks everything.

Exception: pages can be deleted if a redirect is added in `docs.json` to cover the old URL.
Use this for pages that are completely irrelevant (not just superseded) and have no value
remaining on disk.

#### 2. Remove from navigation

Remove the old pages from `docs.json` navigation. They become undiscoverable in the
sidebar but remain accessible via direct URL and Mintlify search.

For docs pages in collapsed sub-sections (e.g. Ultra Swap nested under the Swap nav item),
keep the collapsed group in the nav if removing it would break the page hierarchy. The
`deprecated: true` frontmatter handles the AI exclusion regardless of nav presence.

#### 3. Add `deprecated: true` to frontmatter

Add `deprecated: true` to the frontmatter of every deprecated page. This signals to
`generate-llms-from-docs.js` to exclude the page from `llms.txt`, preventing AI agents
from discovering it.

```mdx
---
title: "Get Quote"
description: "Request a swap quote"
deprecated: true
---
```

This works for both docs pages and API reference pages.

#### 4. Add deprecation callout

Add a `<Warning>` immediately after the frontmatter pointing to the replacement:

```mdx
<Warning>
The Ultra Swap API has been superseded by the [Swap API V2](/docs/swap).
Use [Order & Execute](/docs/swap/order-and-execute) for the recommended swap flow.
</Warning>
```

For docs pages, link to the replacement docs page. For API reference pages, link to the
replacement API reference page.

#### 5. Update `llmsDescription`

Prefix the `llmsDescription` with "DEPRECATED — use [replacement] instead." on every
deprecated page that has one. For pages without `llmsDescription`, add one with the
DEPRECATED prefix.

This catches AI agents that read the page directly (not via llms.txt).

#### 6. Update top-level overview pages

Overview pages (e.g. `api-reference/swap.mdx`, `docs/swap/index.mdx`) should only show
cards and links for the current version. Remove references to deprecated versions so new
readers are not confused by multiple options.

### Result

| Channel | Behaviour |
|---------|-----------|
| **Sidebar nav** | Old version hidden or collapsed — new users don't see it prominently |
| **Direct URL** | Still works — existing bookmarks and links don't break |
| **llms.txt** | Excluded — AI agents discover only current content |
| **Mintlify search** | Still searchable — humans who know what they want can find it |
| **Page content** | Warning callout directs visitors to the replacement |
| **llmsDescription** | DEPRECATED prefix signals to any AI reading the page directly |

### When to apply

Apply this workflow whenever:
- A new API version is released (Swap V2, Trigger V2, Price V3, etc.)
- An API is being sunset or replaced
- An endpoint is removed or merged into another
- Product documentation is rewritten with a new structure or narrative
- A guide becomes obsolete because the APIs it references are deprecated

## Do NOT

- Create new top-level folders without explicit approval — the IA is intentional
- Change `docs.json` theme/branding settings unless specifically asked
- Rename, move, or delete pages without explicit approval — path stability matters
- Assume API behavior — check the OpenAPI specs in `openapi-spec/` or the live API reference
- Write marketing copy — this is developer documentation, not a landing page
- Edit `llms.txt` manually — always regenerate via the script
