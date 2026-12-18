# Information Architecture Decisions

Log every structural decision here with rationale. This is the source of truth
for why the site is organized the way it is. When making IA changes, add an entry
BEFORE making the change.

## Format

```
### [YYYY-MM-DD] Decision Title
**Status:** proposed | accepted | implemented | reverted
**Scope:** navigation | folder-structure | rename | redirect | new-section
**Files affected:** list of files/folders
**Linear issue:** ISSUE-ID (if applicable)

**Context:** Why this decision came up.
**Decision:** What we decided.
**Rationale:** Why this over alternatives.
**Alternatives considered:** What we didn't pick and why.
**Migration notes:** Redirects, link updates, etc.
```

---

## Active Decisions

### [2026-12-17] Transaction submission moves to solana.mainnet.jup.ag (tx-relay)
**Status:** implemented
**Scope:** content | api-reference
**Files affected:** `transaction/submit.mdx`, `api-reference/transaction/submit.mdx`, `openapi-spec/transaction/transaction.yaml`, `swap/build/index.mdx`, `swap/index.mdx`, `swap/quote-and-swap.mdx`, `swap/order-and-execute.mdx`, `swap/multisig.mdx`, `api-reference/swap/execute.mdx`, `openapi-spec/swap/v2/swap.yaml`, `portal/api-keys.mdx`, `ai/trading-mcp.mdx`, `ultra/index.mdx`, `guides/how-to-build-a-swap-with-ultra.mdx`, three related-link lines
**Linear issue:** BUILD-984 (sub-issues BUILD-985 to BUILD-990)

**Context:** Beam is being retired for tx-relay (lu, 2026-12-15). External developers send through `sendTransaction` on `solana.mainnet.jup.ag` with a regular API key, no tip. Docs, the Trading MCP and academy-content still pointed at `tx.jup.ag` / `/tx/v1/submit` with a mandatory 0.001 SOL tip and said `/execute` lands through Beam.
**Decision:** Keep the `/transaction/submit` URL and the Transaction Landing nav item, rewrite the page for `solana.mainnet.jup.ag`, add a "Migrate from tx.jup.ag" section, and remove tip guidance everywhere. `tipAmount` stays documented as an optional `/build` param because swap-api still accepts it. Ultra pages and academy drop the Beam name for neutral wording even though ultra-api still uses Beam (user call: change everything in our repos now). Blog posts and past changelog entries are left as history.
**Rationale:** One URL keeps inbound links and redirects valid. Naming the host instead of the permission label avoids a label we could not read from code.
**Alternatives considered:** A new page for the RPC endpoint (rejected: the use case and URL are the same). Waiting for lu's answers on the legacy shutdown date and `tipAmount` (rejected: none of them change what the docs should say now).
**Migration notes:** No path changes, no redirects. The jup-mcp change (`transaction_submit`) should deploy before this docs PR merges.

### [2026-12-10] Dynamic Swap page under Swap > Advanced
**Status:** implemented
**Scope:** navigation | content
**Files affected:** `swap/advanced/dynamic-swap.mdx`, `swap/advanced/index.mdx`, `docs.json`, `openapi-spec/swap/v2/swap.yaml`
**Linear issue:** BUILD-977

**Context:** Dynamic Swap becomes the default for Swap API flows (SPOT-326). Integrators need to know what it is, how to opt in or out with `dynamicSwap`, and what to check (strict quote parsing, compute units, `maxBytes`).
**Decision:** One page in Swap > Advanced, after Transaction Versions and before Reduce Transaction Size (YY moved both above it), linked from the Advanced overview. `dynamicSwap` added to `/build` in the V2 spec. The docs are written for the state after the default flips (`true`), so they need no follow-up edit; the PR merges when the flip goes live (YY, 2026-12-10). The date and the pre-announcement live in the changelog only.
**Rationale:** It is an opt-in routing behavior on `/build`, like the other Advanced pages. `/quote` is not public, so the page does not mention it (YY, 2026-12-10). `/order` gets no `dynamicSwap` param and the opt-out is not documented there: `/order` integrators should not change how the transaction is routed (YY, 2026-12-10).
**Naming:** Integrators know the feature as JIT; internally it is Dynamic Swap. The page title is just "Dynamic Swap (JIT)" (YY, 2026-12-14, over the "(Swap API)" title pattern). Pages say "Dynamic Swap (JIT)" in titles, the sidebar, cards, link text, headings that introduce it and first mentions, and plain "Dynamic Swap" after that. The `label` value `Dynamic Swap` in responses is unchanged (YY, 2026-12-14).
**Alternatives considered:** A section in `swap/build/index.mdx` (rejected: the page is already long, and the parsing note also applies to `/order`).
**Migration notes:** None. Merge on the day the default flips, not before.

### [2026-11-13] The Ultra overview's canonical points to the Swap API overview
**Status:** implemented
**Scope:** unmaintained | seo
**Files affected:** `ultra/index.mdx`
**Linear issue:** BUILD-811 (follow-up)

**Context:** After the 2026-10-06 canonicals went live (2026-10-19), a spot check (Slack, 2026-11-05) had `best swap api` drop from position 8 to 24. The Ultra overview declared `/docs/swap/order-and-execute` as its canonical, a how-to page that does not answer an overview query, and its `description` still called Ultra "Jupiter's flagship swap API" and said "Start here for most swap integrations". YY (Slack, 2026-11-13): Ultra V1 will not be fully deprecated any time soon, but integrators are actively being moved to Swap V2, so redirects stay off the table.
**Decision:** The Ultra overview's canonical moves to `https://developers.jup.ag/docs/swap`, the Swap API overview (`Solana Swap API`, which has the "best swap API" FAQ), the target the Metis overview (`swap/v1/index.mdx`) already uses. Its `description` drops "flagship" and "Start here" and says the API is superseded by Swap API V2. The body and every other Ultra canonical stay unchanged: endpoint and guide pages keep pointing at their Swap V2 equivalent.
**Rationale:** Overview to overview is the closest match, and it is the mapping the other V1 overview already has. The canonical stays a hint: if Google ignores it, nothing changes.
**Alternatives considered:** (1) Redirect `/ultra` to `/swap`, refused: Ultra stays live for integrators. (2) Drop the canonical, rejected: it would put an unmaintained page back in results for `best swap api`. (3) Rewrite the body's "most advanced" copy, rejected: the 2026-10-06 decision keeps Ultra bodies unchanged for integrators.
**Migration notes:** None for readers. When Ultra is finally deprecated, redirect `/ultra` to `/swap`, not to `order-and-execute`.

### [2026-10-26] Lend Referral docs as lend/referral/ ("Lend Referral" nav group)
**Status:** implemented
**Scope:** new-section | navigation
**Files affected:** `lend/referral/{index,fees,sdk,deposits-and-withdrawals,manage-wrapper,reference}.mdx`, `docs.json`, `lend/index.mdx`, `lend/program-addresses.mdx`, `resources/audits.mdx`, `static/files/audits/lend-referral-{guardian,cantina}.pdf`
**Linear issue:** BUILD-949

**Context:** The Lend Referral program (`LrefWFcNXGnLxnQUdKmuJ1U3fUrFBdNkm6xCfVfWwQW`, private repo `Instadapp/lend-referral`) lets a partner wrap a Jupiter Lend Earn market in its own xToken and take a fee on its users' yield. It had no developer docs. The repo's own `docs/integration.md` and `docs/sdk.md` mix partner-facing behaviour with governance runbooks (deploy, `init_config`, multisig handover) and SDK internals (codegen, golden vectors).
**Decision:** A "Lend Referral" group in the Lend menu, directly after Lend AMM, with six pages, one Diataxis mode each: Overview (explanation: wrapper, roles, onboarding), Fees and Yield (explanation), SDK Quick Start (how-to), Deposit and Withdraw (how-to, for front ends), Manage Your Wrapper (how-to, for the partner), Reference. Audience is a partner who already knows Lend. Governance-only flows (wrapper creation runbook, protocol share overrides, pause, protocol fee claims) are described only by their effect on partners. A card on `lend/index.mdx` and a row on `lend/program-addresses.mdx` link the section.
**Rationale:** The two personas (partner managing a wrapper, front end moving user funds) need different task pages; concepts every page relies on (fees, roles) live once and are linked. Placing it after Lend AMM keeps the core Earn then Borrow order untouched. Pages stay self-contained because the source repo is private.
**Alternatives considered:** (1) One long page per source doc (integration + SDK), rejected: both run past 400 lines and mix modes. (2) Four pages with fees folded into the overview, rejected: the overview would cross ~250 lines and partners look up fees on their own. (3) Nesting under Earn, rejected: Earn's SDK pages target `@jup-ag/lend` (web3.js); this SDK is Kit-only and a separate package.
**Migration notes:** New paths only, no redirects.

### [2026-10-07] Remove the public Portfolio API (v1); keep the hidden v2 B2B surface
**Status:** implemented
**Scope:** folder-structure | navigation | redirect
**Files affected:** deleted `portfolio/{index,jupiter-positions}.mdx`, `api-reference/portfolio/{get-positions,get-staked-jup,get-platforms}.mdx`, `openapi-spec/portfolio/portfolio.yaml`; edited `docs.json` (removed Portfolio nav group + Portfolio API Reference group + 3 redirects), `portal/plans.mdx`, `portal/api-keys.mdx`, `ai/trading-mcp.mdx`, `ai/skills.mdx`, `generate-llms-from-docs.js`, `llms.txt`
**Linear issue:** BUILD-915

**Context:** Portfolio API is no longer a public product — usage is B2B-only going forward (YY, https://t.me/jup_dev/175). The ask was to remove it from the docs entirely, with no replacement/migration info ("there isn't really a space for this").
**Decision:** Delete the public v1 Portfolio docs, API reference, and OpenAPI spec, and remove all public mentions (nav, plans credit table, api-keys permission list, Trading MCP + skills capability lists, llms.txt generator). **Keep** the already-hidden v2 pages (`portfolio/v2/index.mdx`, `api-reference/portfolio/v2/get-positions.mdx`, `openapi-spec/portfolio/v2/portfolio.yaml`) — they are `hidden: true`, out of nav, and excluded from llms.txt, serving as the B2B surface shared by direct URL with whitelisted orgs.
**Rationale:** v1 was the public surface being retired; v2 was always the hidden whitelist-gated B2B surface, so it stays. The old v1 URLs redirect to `/get-started` rather than 404: three of them (`/portfolio-api`, `/portfolio/positions`, `/data-api`) were added six days earlier in PR #958, the dead-URL cleanup for paths still receiving traffic, so deleting them would have reverted part of BUILD-894 immediately after it landed.
**Alternatives considered:** (1) Redirect old v1 URLs to v2 — rejected, v2 is whitelist-gated B2B, not for public traffic. (2) Delete v2 too — rejected, YY explicitly said keep the v2 page. (3) Let the old URLs 404 — rejected, it regresses PR #958. (4) Keep a short notice page at `/portfolio` explaining the removal — rejected, nothing public is left to explain and the product is B2B-only.
**Migration notes:** Eight redirects to `/get-started` cover every removed public path: the five deleted pages (`/portfolio`, `/portfolio/jupiter-positions`, the three `/api-reference/portfolio/*`) and the three redirect sources whose destinations were deleted (`/portfolio-api`, `/portfolio/positions`, `/data-api`). Sources are exact paths, not wildcards, so the hidden v2 pages at `/portfolio/v2` and `/api-reference/portfolio/v2/get-positions` are not shadowed. The deleted `openapi-spec/portfolio/portfolio.yaml` has no redirect (raw file). `mint broken-links` and `node check-redirects.js` both pass. No changelog entry — not a public API change beyond removal, and the product is now B2B-only.
### [2026-10-02] llms.txt links API reference pages to their `.md` twins; OpenAPI specs listed once
**Status:** implemented
**Scope:** new-section
**Files affected:** `generate-llms-from-docs.js`, `llms.txt`, `ai/llms-txt.mdx`

**Context:** `llms.txt` linked the 85 API reference entries to their product's OpenAPI YAML (the same 29 KB `swap.yaml` three times for `/order`, `/execute`, `/build`) instead of the page. An agent looking up one endpoint downloaded the whole product spec, the per-page `llmsDescription` sat on a URL that was not the page, and the docs inventory counted those 85 pages as "missing from llms.txt" (sitemap 238 vs llms.txt 172 on 2026-09-24). AI agents are the majority reader of this site (127k hits vs 58k human over the 30 days to 2026-09-30, 56% of them on `.md` twins), so the index they start from matters.
**Decision:** Every entry links to the page's `.md` twin, API reference included; the twin of an API reference page embeds the part of the spec it documents (`api-reference/swap/order.md` is 15 KB against 29 KB for the full YAML). The specs are listed once in a new `## OpenAPI specifications` section before the Developer Platform footer, with `info.title` read from the YAML and the number of documented endpoints, for agents that want a whole product in one file. The preamble names the docs MCP server at its real address, `https://developers.jup.ag/docs/mcp` (it said `developers.jup.ag/mcp`, which 404s).
**Rationale:** One URL per page keeps the index consistent with the sitemap and the inventory, gives agents the smallest useful fetch, and keeps the full spec one hop away.
**Alternatives considered:** Keeping the YAML link and adding `.md` as a second link per entry, rejected: doubles the list for no gain. Dropping the YAML entirely, rejected: agents generating clients want the whole spec.
**Migration notes:** None. `llms.txt` regenerated; the example on `ai/llms-txt.mdx` updated to the current format.
### [2026-10-06] Ultra and Swap V1 pages declare a Swap V2 canonical instead of redirecting
**Status:** implemented
**Scope:** unmaintained | seo
**Linear issue:** BUILD-811
**Files affected:** `ultra/*.mdx` (14 of 16), `api-reference/ultra/*.mdx` (5 of 7), `swap/v1/*.mdx` (7 of 8), `api-reference/swap/v1/*.mdx` (4)

**Context:** BUILD-811 proposed redirecting the unmaintained Ultra pages to Swap V2 so that the `best swap api` ranking held by `/docs/ultra` (position 8) consolidates onto the maintained Swap V2 pages (BUILD-811 names `/docs/swap/order-and-execute` as the destination for the overview). Anmol (Slack, 2026-10-06): Ultra stays live and hidden until every integrator, Robinhood included, has migrated; integrator engineers still refer to those pages. Redirects are therefore off the table.
**Decision:** Keep every page, URL and body unchanged and add a `canonical` frontmatter pointing at the Swap V2 page that replaces it (the mapping of the three migration guides: Ultra to Meta-Aggregator, Metis to Meta-Aggregator, Metis to Router). Mintlify renders it as `<link rel="canonical">` and `og:url` (verified on a preview, 2026-10-06). `ultra/get-balances`, `ultra/get-holdings`, `api-reference/ultra/balances` and `api-reference/ultra/holdings` get no canonical: their replacement was the public Portfolio API, removed on 2026-10-07 (BUILD-915), and the hidden Portfolio v2 B2B pages are not a public target. `swap/v1/payments-through-swap` gets no canonical: `/build` is ExactIn only, so there is no V2 equivalent.
**Rationale:** Google treats a canonical as a strong hint, so the ranking signal moves to the maintained page while integrators keep full access. Worst case, Google ignores the hint and nothing changes. `noindex` would drop the ranking instead of moving it.
**Alternatives considered:** Redirects, refused by Anmol. `noindex`, loses the signal. Doing nothing, leaves a deprecated page as the ranked one.
**Migration notes:** None for readers. When Ultra is finally deprecated, replace these canonicals with real redirects to the same targets (the `/ultra-api/*` redirects added in PR #958 must then be repointed too, see the Redirect Log). The overview's target changed to `/swap` on 2026-11-13 (see that entry).

### [2026-08-25] Split the MM webhook (V1) page; version-scoped routing slugs
**Status:** implemented
**Scope:** folder-structure | navigation | rename | redirect
**Files affected:** `swap/routing/amm/{integration,market-listing}.mdx`, `swap/routing/rfq/v1/{overview,webhook-api,quoting,settlement}.mdx`, `swap/routing/rfq/v2/streaming.mdx`, `docs.json`, plus cross-link updates in `swap/index.mdx`, `swap/jupiterz/index.mdx`, `resources/support.mdx`, `swap/v1/common-errors.mdx`, `guides/how-to-build-a-custom-swap-with-metis.mdx`
**Linear issue:** BUILD-812

**Context:** Refinement of the 2026-08-14 decision. YY flagged (1) the MM webhook (V1) page was too loaded (16 topics in 177 lines) and (2) the routing slugs were generic/stale (`rfq-integration` gave no version signal; `dex-integration` still said "dex" after the DEX → AMM rename). Done pre-merge (PR #946 not yet public) so the rename is cheapest and redirects keep the briefly-public URLs working.
**Decision:** Move the whole `swap/routing/` sub-tree to a version-scoped hierarchy chosen once so URLs never need changing again, and split the V1 page into a landing + 3 sub-pages (V2 stays one page, YY):
- `swap/routing/amm/integration` (was `dex-integration`), `swap/routing/amm/market-listing` (was `market-listing`).
- `swap/routing/rfq/v1/overview` (was `rfq-integration`, landing "Webhook Integration (V1)") + new siblings `rfq/v1/webhook-api` ("Webhook API"), `rfq/v1/quoting` ("Quoting and fills"), `rfq/v1/settlement` ("Settlement and special cases").
- `swap/routing/rfq/v2/streaming` (was `rfq-streaming`).
Content was moved verbatim, not rewritten; the landing gained a `<CardGroup>` to the sub-pages. The only anchor that moved (`#order-engine`) was repointed to `rfq/v1/settlement#order-engine` on both referencing pages.
**Rationale:** `amm/*` + `rfq/v{1,2}/*` mirrors the two nav sub-groups and is future-proof (V3 → `rfq/v3/*`; new AMM pages → `amm/*`) without further URL churn. V1/V2 are concurrent variants, so both are version-scoped (not the latest-drops-the-prefix pattern). The 4-page V1 split matches the DCA/Limit-Order precedent (split at ~200 lines / 3+ topics).
**Alternatives considered:** (1) RFQ-only rename leaving AMM stale — rejected by YY, fix both. (2) Keep existing URLs, only new sub-pages nested — rejected: mixed depths (`rfq-integration` at top level, its own children under `rfq/v1/`) read as inconsistent. (3) Split V2 too — rejected, 120 lines of tightly-coupled protocol.
**Migration notes:** Four new `/swap/routing/*` → new-slug redirects added; the three pre-existing `/routing/*` redirects repointed directly to the final URLs to avoid chains. `check-redirects.js` and `mint broken-links` both pass. See the Redirect Log below.

### [2026-08-14] JupiterZ docs consolidated under Swap; rfq-docs site retired
**Status:** implemented
**Scope:** navigation | new-section
**Files affected:** `swap/jupiterz/index.mdx`, `openapi-spec/swap/v2/jupiterz.yaml`, `api-reference/swap/jupiterz/{order,global-order,execute}.mdx`, `swap/routing/rfq-integration.mdx`, `swap/routing/rfq-streaming.mdx`, `swap/routing/dex-integration.mdx`, `docs.json`
**Linear issue:** BUILD-812

**Context:** JupiterZ/RFQ docs lived in a separate Docusaurus site (`jup-ag/rfq-docs`, jupiterz.jup.ag). The site is no longer maintained; this repo is now the only home. Its PR #12 added integrator docs for the new standalone JupiterZ API (`api.jup.ag/swap/v2/jupiterz`).
**Decision:** Everything nests under the Swap menu (YY). New group **"JupiterZ (RFQ)"** directly under Router: `swap/jupiterz/index` + 3 API reference pages backed by `openapi-spec/swap/v2/jupiterz.yaml`. Routing Integration regrouped into two nested sub-groups: **"Integrate AMM into Metis"** (`dex-integration` retitled DEX → AMM, `market-listing`) and **"Integrate MM into JupiterZ (RFQ)"** (`rfq-integration` reworked in place as "Webhook Integration (V1)", new `rfq-streaming` as "Streaming Integration (V2)"). MM docs are streamlined on the BUILD-774 rule: docs own process/architecture/operations; code mechanics defer to the public `rfq-webhook-toolkit` and `rfq-v2-sdk` repos. The rfq-docs Stats section was deliberately not ported (placeholder + orphaned localhost indexer doc).
**Rationale:** The standalone API is a swap API and MM integration is routing integration, so one product menu keeps JupiterZ discoverable next to the paths it competes with. Reworking `rfq-integration` in place preserves the URL (no redirect); nesting keeps the Routing Integration group scannable as it grows.
**Alternatives considered:** (1) A new top-level "JupiterZ" Docs menu item — rejected by YY, stays under Swap. (2) Porting all 24 rfq-docs pages 1:1 — rejected, mechanics belong next to the code (drift failure mode from BUILD-774).
**Migration notes:** No path changes in this repo, no redirects. New URLs only. Follow-ups outside this repo: retire/redirect jupiterz.jup.ag to these pages, and repoint `rfq-webhook-toolkit`/`rfq-v2-sdk` READMEs at developers.jup.ag.

### [2026-07-13] Split the DCA guide into Create / Track / Cancel pages
**Status:** implemented
**Scope:** folder-structure | navigation
**Files affected:** `trigger/dca.mdx`, `trigger/dca-history.mdx` (new), `trigger/dca-cancel.mdx` (new), `docs.json`
**Linear issue:** DEV-623 (DCA v2 Docs)

**Context:** The DCA guide was a single ~410-line page while the sibling Limit Order product is split across four pages (Lifecycle, Create Order, Manage Orders, Order History). The lopsided sidebar prompted the split.
**Decision:** Split DCA into three pages under the `DCA` sidebar group, mirroring Limit Order's shape:
- `trigger/dca` (unchanged URL) — Create: how it works, order types, quick start, params, validation, price-conditional, create-time errors.
- `trigger/dca-history` (new) — Track: history endpoints, fields, states, how rounds fill, fees and slippage.
- `trigger/dca-cancel` (new) — Cancel: two-step withdrawal, no-edit note.
The canonical error table stays on `trigger/dca` (`#errors`); the other two link to it.
**Rationale:** Parity with Limit Order and shorter, task-focused pages. Keeping `/trigger/dca` as the create/overview URL means no redirect (the page was new and unmerged, so the two new URLs break nothing).
**Migration notes:** No redirects (page was not yet public). `llms.txt` regenerated; all three pages carry scoped `llmsDescription`.

### [2026-07-10] Rename "Trigger" nav item to "LO & DCA"; mark Recurring (DCA V1) unmaintained
**Status:** implemented
**Scope:** navigation | rename | unmaintained
**Files affected:** `docs.json`, `recurring/*` (8 guide pages), `api-reference/recurring/*` (6 pages)
**Linear issue:** DEV-623 (DCA v2 Docs)

**Context:** Trigger V2 unified Limit Orders (LOv2) and DCA (DCAv2) under one backend, all served at `/trigger/v2/*` (confirmed by Yusuf, DCA lead: the `/trigger` prefix is the platform-side surface). The docs had a "Trigger" dropdown item (holding LOv2 + DCAv2) plus a separate legacy "Recurring" item, which is the standalone DCA V1 API, now superseded.
**Decision:**
- Rename the "Trigger" Docs-dropdown item to **"LO & DCA"** (label only, no page paths change).
- Regroup its sidebar into shared + product sub-sections: `Get Started` (index, authentication), `Limit Order` (lifecycle, create-order, manage-orders, order-history), `DCA` (dca), `Resources` (best-practices, errors). API Reference split into `Authenticate & Vault` (incl. shared deposit-craft), `Limit Order`, `DCA`, `History`.
- Mark the standalone **Recurring (DCA V1)** product unmaintained: remove the "Recurring" item from nav, keep the `recurring/*` files on disk (URLs stay live), add an `UNMAINTAINED:` `llmsDescription` prefix and a `<Warning>` pointing to [DCA](/trigger/dca) on every Recurring guide and API-reference page. No `deprecated: true`.
**Rationale:** LOv2 and DCAv2 are the same product family ("trigger orders", time- vs price-triggered) on one API, so one dropdown with clear LO/DCA sub-sections matches the API shape without duplicating the shared auth/vault/deposit flow. Renaming the nav label (not the file paths) avoids any redirect. Marking Recurring unmaintained (not deprecated) matches the Trigger V1 / Metis V1 precedent: it still works, just superseded.
**Alternatives considered:** (1) Separate "Limit Order API" and "DCA API" dropdown items — rejected because auth/vault/deposit are shared; one item with sub-sections avoids duplication. (2) Rename the legacy "Recurring" item instead of "Trigger" — rejected, the LOv2+DCAv2 content already lives under "Trigger" and Recurring is V1.
**Migration notes:** No path changes, so no redirects. `recurring/*` URLs remain reachable directly; the generator excludes them from `llms.txt` once out of nav (UNMAINTAINED prefix is the safety net for direct hits).

### [2026-07-02] Lend AMM integration guide as lend/dex/ ("Lend AMM" nav group)
**Status:** implemented
**Scope:** new-section | navigation
**Files affected:** `lend/dex/index.mdx`, `lend/dex/typescript.mdx`, `lend/dex/api.mdx`, `lend/dex/cpi.mdx`, `lend/dex/errors.mdx`, `docs.json`, `lend/program-addresses.mdx`
**Linear issue:** DEV-690

**Context:** Fluid (who built Jupiter Lend) published a swap integration guide for their Solana DEX so that routers/aggregators other than Jupiter can route through Jupiter Lend as a DEX. Source is the DEX docs on the `dex-deployments` branch of the private `Instadapp/fluid-contracts-solana` repo.
**Decision:** Port as a public "Lend AMM" group in the Lend nav, ordered Earn → Borrow → Lend AMM (directly after Borrow, per YY). Page titles: "AMM Overview" (`index`, includes condensed architecture), "AMM SDK" (`typescript`), "AMM APIs" (`api`, coming-soon stub with `sidebarTitle: "AMM APIs (coming soon)"`), "AMM CPI Integration" (`cpi`), "AMM Errors" (`errors`). Product branded **Lend AMM** in prose (was briefly "Jupiter Lend DEX"; renamed per YY). "DEX" is reserved for the on-chain program (the DEX program, `jupZ4m2…`) and code identifiers (`Dex`, `dex_id`, `DexOperation`, `Dex*` error names). File paths stay at `lend/dex/` (match the program name; preview links already shared). No links to the private source repo; pages are self-contained.
**Rationale:** YY initially asked for preview-link-only, then decided pages go in nav un-hidden, then set the AMM naming convention. 5 source pages collapsed: the standalone architecture page was background the overview half-duplicated, so it was folded into the index. TypeScript and CPI stay separate (distinct audiences, each near the ~200-line split threshold); errors is a shared lookup reference linked from both.
**Alternatives considered:** (1) Hidden pages (original ask), superseded by YY's call to publish in nav. (2) Merging errors into CPI, rejected because the TypeScript path needs the same table. (3) Porting the full upstream doc set (pricing, swaps internals, liquidity actions), out of scope, swaps only. (4) Renaming paths to `lend/amm/`, rejected to keep preview links stable.
**Migration notes:** New paths only, no redirects needed.

### [2026-06-17] Portal nav ordered by developer journey, not feature-vs-reference
**Status:** implemented
**Scope:** navigation
**Files affected:** `docs.json` (Get Started tab, Portal group)
**Linear issue:** DEV-554

**Context:** Documenting the new portal features (organizations, API keys, firewall, logs, analytics, security) needed a nav home. A first pass split Portal into "Platform Features" + "Reference", but "Reference" became a catch-all that buried high-intent pages, especially Plans and Pricing, under a dry "reference" label.
**Decision:** Order the Portal group by the developer's journey and surface the highest-value pages first:
1. `setup` (Getting Started, pinned at top, ungrouped)
2. **Plans & Limits** group: `plans`, `rate-limits` (cost and constraints are an early evaluation decision)
3. **Platform Features** group: `organizations`, `api-keys`, `firewall`, `logs`, `analytics`, `security` (in rough order of adoption: set up, secure, observe, account)
4. **Reference** group: `responses`, `latency`, `migration`, `faq` (true lookup plus decreasing-value helpers)
**Rationale:** A developer checks cost and limits right after "how do I start", before feature deep-dives, so Plans & Limits moves from last to second. Keeps Platform Features one coherent block. Reference now matches its contents (lookup + helpers) instead of hiding pricing.
**Alternatives considered:** (1) Keep Plans/Rate Limits inside a single "Reference" group — rejected, buries pricing. (2) Split Migration + FAQ into a separate "Help" group — deferred to avoid an extra sidebar group; revisit if Reference feels mixed.
**Migration notes:** No path changes, nav reorder only. No redirects needed.

### [2026-03-09] Extract sub-guides from comprehensive guides
**Status:** accepted
**Scope:** folder-structure
**Files affected:** `guides/` section
**Linear issue:** DEVREL-56 (spawned DEVREL-68, DEVREL-69)

**Context:** The Metis Swap guide (DEVREL-56) grew to cover quoting, building, signing, sending, error handling, route debugging, and execution optimisation. Cramming it all into one page made it too long and hard to navigate.
**Decision:** When a guide exceeds ~200 lines or covers 3+ distinct topics, extract focused sub-guides into separate Linear issues.
**Rationale:** Shorter, focused pages are easier to find, link to, and maintain. Each sub-guide can be reviewed independently.
**Alternatives considered:** Keep everything in one long page with anchor links. Rejected because it makes navigation and updates harder.

### [2026-03-10] Restructure Trigger API reference and docs for V2
**Status:** implemented
**Scope:** folder-structure | navigation | redirect
**Files affected:** `docs/trigger/`, `api-reference/trigger/`, `openapi-spec/trigger/`, `docs.json`
**Linear issue:** DEVREL-75

**Context:** Trigger Order API V2 introduced vault-based architecture. Needed docs pages, API reference, and OpenAPI spec for V2 while preserving V1.
**Decision:**
- Docs: V2 pages as main `docs/trigger/` section, V1 moved to `docs/trigger/v1/` in collapsed dropdown (`"expanded": false`)
- API reference: restructured from `api-reference/trigger/` (V1) + `api-reference/trigger-v2/` (V2) to `api-reference/trigger/v1/` + `api-reference/trigger/v2/` with overview at `api-reference/trigger`
- OpenAPI specs: `openapi-spec/trigger/v1/trigger.yaml` + `openapi-spec/trigger/v2/trigger.yaml`
**Rationale:** Matches the established pattern used by Price API (`price/v2`, `price/v3`) and Tokens API (`tokens/v1`, `tokens/v2`). Consistent structure makes it easier to add V3 in the future.
**Alternatives considered:** Separate top-level groups (`Trigger V1`, `Trigger V2`) — rejected because it doesn't match existing API patterns.
**Migration notes:** Redirects added for old V1 API reference paths (`/api-reference/trigger/create-order` → `/api-reference/trigger/v1/create-order`, etc.). No redirects needed for `trigger-v2` paths as they never existed in prod.

### [2026-03-12] Restructure Lend docs into Earn/Borrow/Advanced hierarchy
**Status:** implemented
**Scope:** folder-structure | navigation | redirect
**Files affected:** `docs/lend/`, `docs.json`
**Linear issue:** DEVREL-74

**Context:** Lend docs were initially structured as flat groups (Architecture, Lend API, Lend SDK). The product has two distinct user journeys (depositing to earn yield vs borrowing against collateral) plus advanced CPI recipes.
**Decision:**
- Top-level: overview, architecture, API-vs-SDK comparison, getting started
- Subfolders: `earn/` (deposit, withdraw, read-data, API), `borrow/` (create-position, deposit, borrow, repay, withdraw, combined, CPI, API), `flashloan/`, `liquidity/` (overview, analytics), `advanced/` (multiply, unwind, repay-with-collateral, vault-swap), `resources/` (IDL/types)
- Two redirects: `/docs/lend/sdk` → `/docs/lend/api-vs-sdk`, `/docs/lend/liquidation` → `/docs/lend/borrow/liquidation`
**Rationale:** Mirrors the Earn/Borrow product distinction. Keeps advanced CPI recipes separate from basic SDK usage so beginners aren't overwhelmed. Consistent with how other products (Ultra, Trigger) use subfolders for distinct capabilities.
**Alternatives considered:** Keep flat structure with all pages at `docs/lend/`. Rejected because 20+ pages in one folder is hard to navigate and doesn't reflect the two-sided product model.

### [2026-03-17] Swap API V2 docs structure
**Status:** implemented
**Scope:** folder-structure | navigation | new-section
**Files affected:** `docs/swap/`, `docs/swap/v2/`, `api-reference/swap/`, `openapi-spec/swap/v2/`, `docs.json`
**Linear issue:** DEVREL-83

**Context:** Jupiter unified its swap APIs (Ultra and Metis) into a single Swap API at `api.jup.ag/swap/v2`. Needed a complete documentation structure for three endpoints (`/order`, `/build`, `/execute`) while preserving existing V1 docs.
**Decision:**
- Top-level overview at `docs/swap/index.mdx` with comparison table (order vs build)
- V2 pages: `order-and-execute.mdx`, `build/index.mdx`, `build/other-instructions.mdx`, `routing.mdx`, `fees.mdx`, `migration.mdx`
- Advanced guides as standalone pages under `docs/swap/v2/advanced/` (CU simulation, gasless, reduce latency, reduce tx size)
- Existing Metis pages moved to `docs/swap/v1/` with collapsed nav
- API reference: `api-reference/swap/v2/` with `order.mdx`, `build.mdx`, `execute.mdx`
- OpenAPI spec: `openapi-spec/swap/v2/swap.yaml`
**Rationale:** Follows the same V1/V2 restructure pattern established by Trigger (DEVREL-75). V2 is primary, V1 collapsed. Advanced guides split into individual pages to avoid one long page (per DEVREL-56 decision).
**Alternatives considered:** Keeping advanced as a single page. Rejected because each technique (gasless, CU sim, reduce tx size) is a distinct use case that benefits from its own page.
**Migration notes:** V1 paths preserved at `docs/swap/v1/`. No redirects needed as old Metis paths were already at `docs/swap/`.

### [2026-03-19] Move Advanced group to top-level nav sibling
**Status:** implemented
**Scope:** navigation
**Files affected:** `docs.json`
**Linear issue:** DEVREL-83

**Context:** Advanced pages were nested inside the Swap V2 group in the sidebar, making them harder to discover.
**Decision:** Move "Advanced" group to be a sibling of the Swap V2 group at the same nesting level.
**Rationale:** Advanced techniques apply across both `/order` and `/build` paths, so they shouldn't be nested under either. Top-level placement improves discoverability.

---

## Content Type Definitions

Reference these when deciding where new content belongs:

| Section         | Purpose                          | Format                  | Example                                    |
|-----------------|----------------------------------|-------------------------|--------------------------------------------|
| `get-started/`  | Onboarding, first steps          | Sequential, short       | "Get your API key", "Choose your product"  |
| `docs/`         | Core product documentation       | Explanatory, deep       | "How Swap API works", "Routing engine"   |
| `guides/`       | Task completion, how-to          | Step-by-step, hands-on  | "Integrate Ultra in 10 min", "Add fees"    |
| `api-reference/`| Endpoint specs, params, schemas  | Generated from OpenAPI  | GET /swap/v2/order                        |
| `tool-kits/`    | SDK/toolkit integration          | Setup + usage           | Plugin embed, Wallet Kit                   |
| `portal/`       | Platform features                | Feature-oriented        | API key management, pricing, rate limits, usage dashboard        |
| `ai/`           | AI workflow and agent resources  | Reference + how-to      | llms.txt, skill.md, AI agent integration   |
| `resources/`    | Support, community, brand        | Reference               | Discord links, brand kit                   |
| `updates/`      | Changelog                        | Chronological           | "Ultra V3 launch", "New rate limits"       |

## Redirect Log

Track all redirects added to `vercel.json` here for visibility:

| Old Path | New Path | Date | Reason |
|----------|----------|------|--------|
| `/api-reference/trigger/create-order` | `/api-reference/trigger/v1/create-order` | 2026-03-10 | V1/V2 restructure (DEVREL-75). REMOVED 2026-07-09 (DEV-724): after DEVREL-115 the V2 page lives at the unprefixed URL, so this redirect shadowed it. Unprefixed URL now serves V2. |
| `/api-reference/trigger/execute` | `/api-reference/trigger/v1/execute` | 2026-03-10 | V1/V2 restructure (DEVREL-75) |
| `/api-reference/trigger/cancel-order` | `/api-reference/trigger/v1/cancel-order` | 2026-03-10 | V1/V2 restructure (DEVREL-75). REMOVED 2026-07-09 (DEV-724): same shadowing as create-order. |
| `/api-reference/trigger/cancel-orders` | `/api-reference/trigger/v1/cancel-orders` | 2026-03-10 | V1/V2 restructure (DEVREL-75) |
| `/api-reference/trigger/get-trigger-orders` | `/api-reference/trigger/v1/get-trigger-orders` | 2026-03-10 | V1/V2 restructure (DEVREL-75) |
| `/ai/ecosystem` | `/ai` | 2026-03-23 | Ecosystem page removed in AI section rework (PR #857) |

### [2026-03-23] Tabs-based navigation with per-product dropdown menu
**Status:** implemented
**Scope:** navigation | folder-structure | redirect
**Files affected:** `docs.json`, `generate-llms-from-docs.js`, `llms.txt`, `docs/swap/`, `api-reference/swap/`, `docs/trigger/`, `api-reference/trigger/`
**Linear issue:** DEVREL-115

**Context:** Original tabs-based nav with separate Docs, API Reference, Guides, and Tool Kits tabs didn't scale. Developers had to jump between tabs to understand one product. AI/LLM retrieval got fragmented context. Anchors-based nav was tried but Mintlify's product switcher had UX issues, so we switched to tabs with a dropdown menu.
**Decision:**
- Root nav uses tabs (mint theme): Get Started, Docs, AI, Tool Kits, Changelog, Resources
- Docs tab uses dropdown menu (`menu` with `item` entries) for product selection (Swap, Tokens, Price, Lend, Trigger, Recurring, Prediction, Perps, More)
- Docs + guides + API ref colocated per product within each menu item
- API versioning: latest version has no URL prefix, legacy keeps prefix (Next.js pattern)
- Swap: two versions (Swap V2 Latest, Swap V1 Unmaintained - Ultra V1 and Metis merged into single Swap V1)
- Trigger: two versions (Trigger V2 Latest, Trigger V1 Unmaintained)
- Routing merged into Swap as a group (not a standalone product)
- Tokens and Price split into separate menu items
- Thin products (Portfolio, Send, Studio, Lock) combined into "More"
- Consistent group naming: no "API" suffix on first groups (Swap, Trigger, Recurring)
- Guides distributed to parent products; guides index page in Get Started for browse-all
- AI section uses environment-based tool guide (local agents vs hosted agents)
- llms.txt generator rewritten to walk nav tree directly (tabs -> groups/menu -> pages)
- get-started/overview deprecated (redundant with landing page)
- Get Started is a tab with groups (Portal, setup pages), not a product
- Tool Kits is a tab with groups (Plugin, Wallet Kit, Referral Program)
**Rationale:** Tabs with dropdown menu gives product-centric navigation without the UX issues of anchors/product switcher. Single retrieval gets full product context for both humans and LLMs.
**Alternatives considered:**
1. Anchors with product switcher - tried, reverted due to Mintlify UX issues with version selectors.
2. Keep separate tabs with cross-linking - rejected because it fragments product context.
**Migration notes:** Redirects added for all old /v2/ swap and trigger URLs, old /docs/routing/* paths. Two orphaned guides (Ultra swap, Metis custom swap) deprecated with Warning callouts. Theme: mint.

### [2026-03-28] Move all doc paths under /docs/* via Mintlify toggle
**Status:** implemented
**Scope:** folder-structure | redirect
**Files affected:** `docs.json`, 120+ MDX files, `generate-llms-from-docs.js`, `llms.txt`, `CLAUDE.md`, 13 product folders moved
**Linear issue:** DEVREL-133

**Context:** Developer Platform is taking over `dev.jup.ag`. All docs URLs need to move under `/docs/*` so the gateway can route with a single prefix instead of 9 separate ones.
**Decision:**
- Use Mintlify's "Host at /docs" toggle instead of moving folders into a `docs/` subfolder
- Move 13 product folders (swap, tokens, price, lend, lock, perps, portfolio, prediction, recurring, send, studio, trigger, ultra) OUT of `docs/` to repo root so the toggle doesn't cause `/docs/docs/...` double-prefixing
- All internal links and redirects use unprefixed paths (Mintlify handles the `/docs/` prefix automatically)
- All Mintlify-managed pages live under `/docs/` prefix, no exceptions. No gateway path rewriting.
- `llms.txt` generator updated with `/docs/` subpath for all content URLs
- Only `developers.jup.ag/docs` points to Mintlify
**Rationale:** The toggle approach is the only way to serve `llms.txt` and `skill.md` at `/docs/llms.txt` and `/docs/skill.md` (Mintlify only serves these from repo root). Moving content into a `docs/` folder would cause double-prefixing. Keeping all Mintlify content strictly under `/docs/` with no holdouts simplifies gateway routing to a single prefix rule.
**Alternatives considered:**
1. Move content folders into `docs/` subfolder (Option A) — rejected because it causes `/docs/docs/...` with the toggle, and without the toggle `llms.txt` can't be served under `/docs/`.
2. No toggle, just folder moves — rejected because `llms.txt` and `skill.md` would only be accessible at root, not at `/docs/llms.txt`.
3. Gateway path rewriting for root URL holdouts (blog, changelog, resources, legal) — initially implemented, then rejected in favor of the simpler approach of putting everything under `/docs/`.

### [2026-03-31] Cloudflare domain-level redirects for old paths
**Status:** implemented
**Scope:** redirect
**Files affected:** Cloudflare redirect rules (external to this repo)
**Linear issue:** DEVREL-133

**Context:** After deploying PR #864 (DEVREL-133), old URLs without the `/docs/` prefix (e.g. `/get-started`, `/swap/order-and-execute`) would 404 since all content now lives under `/docs/*`. These old paths are shared in bookmarks, indexed by search engines (Google), and cached by AI agents.
**Decision:** Add Cloudflare domain-level redirects on `dev.jup.ag` to redirect old root paths to their `/docs/` equivalents (e.g. `/get-started` -> `/docs/get-started`). This is handled outside the docs repo at the infrastructure level.
**Rationale:** Domain-level redirects are the cleanest solution: they catch all traffic before it hits Mintlify, preserve SEO link equity, and don't require maintaining redirect rules in `docs.json` or `vercel.json`. Keeps the docs repo focused on content, infrastructure concerns handled at the edge.

## Redirect Log

| Old path | New path | Date | Reason |
|----------|----------|------|--------|
| `/docs/swap/*` | `/swap/*` | 2026-03-28 | Product folders moved to root for toggle compatibility (DEVREL-133) |
| `/docs/tokens/*` | `/tokens/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/price/*` | `/price/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/lend/*` | `/lend/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/lock/*` | `/lock/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/perps/*` | `/perps/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/portfolio/*` | `/portfolio/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/prediction/*` | `/prediction/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/recurring/*` | `/recurring/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/send/*` | `/send/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/studio/*` | `/studio/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/trigger/*` | `/trigger/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/docs/ultra/*` | `/ultra/*` | 2026-03-28 | Product folders moved to root (DEVREL-133) |
| `/changelog` | `https://developers.jup.ag/changelog` | 2026-07-15 | Changelog consolidated on dev platform blog. `docs.json` redirect with an external destination; Mintlify's schema only documents internal paths, so verify in prod after deploy (DEV-718) |
| `/api-reference/trigger/v2` | `/api-reference/trigger/challenge` | 2026-08-03 | Destination fix (BUILD-472): previously pointed at `/api-reference/trigger/index`, which 404s in prod (no such page). Repointed to the first Trigger V2 API reference page, matching the `/api-reference/swap/v1` → `.../quote` pattern. Caught by `check-redirects.js` on its first run |
| `/swap/routing/dex-integration` | `/swap/routing/amm/integration` | 2026-08-25 | Version-scoped routing slugs (BUILD-812): `dex-integration` renamed to `amm/integration` after the DEX → AMM rename. The old `/routing/dex-integration` redirect was repointed to the new URL to avoid a chain |
| `/swap/routing/market-listing` | `/swap/routing/amm/market-listing` | 2026-08-25 | Version-scoped routing slugs (BUILD-812). Old `/routing/market-listing` redirect repointed to the new URL |
| `/swap/routing/rfq-integration` | `/swap/routing/rfq/v1/overview` | 2026-08-25 | Version-scoped routing slugs (BUILD-812): MM webhook V1 page became the landing of the split `rfq/v1/*` group. Old `/routing/rfq-integration` redirect repointed to the new URL |
| `/swap/routing/rfq-streaming` | `/swap/routing/rfq/v2/streaming` | 2026-08-25 | Version-scoped routing slugs (BUILD-812). `rfq-streaming` was new in PR #946 but briefly preview-public, so a redirect was added |
| 401 dead paths (see PR #958) | per family, see below | 2026-09-24 | Dead-URL cleanup (BUILD-894): the Mintlify analytics inventory listed 1,875 paths returning 404 with 46,951 views in 90 days (2,475 paths / 53,405 views by 2026-10-02). Rules cover about 91% of that traffic; the `/docs/:slug*` double-prefix rule ships in its own PR so it can be verified alone in production. Review changes (Anmol, 2026-10-01): the `/api/*` catch-all now sends each old API-reference family to its own product landing (`/api/lend-api/:slug*` -> `/lend`, etc.) and the remainder to `/get-started` instead of the Swap order page; `/changelog/<month>` passes the slug through to the live dev-platform post for the 16 months that exist, unknown slugs still go to the changelog index (the dev platform serves a soft 200 for unknown changelog slugs, so a blind pass-through would land on an empty page). Families: (1) old Docusaurus dev.jup.ag paths (`/swap-api/*` -> `/swap/v1/*` exact equivalents then `/swap`, `/ultra-api/*` -> `/ultra/*`, `/price-api*` -> `/price`, `/token-api*` -> `/tokens`, `/trigger-api/*`, `/recurring-api/:slug*` -> `/recurring/:slug*`, `/perp-api/*` -> `/perps/*`, `/lend-api/*`, `/send-api/:slug*`, `/studio-api/:slug*`, `/api-setup`/`/api-rate-limit`/`/api-payment-method`/`/api-faq` -> `/portal/*`, `/api/*` -> `/api-reference/*`, `/apis/*`, `/old/*`, `/legacy/*`, `/additional-topics/*`); (2) old station.jup.ag user guides (`/guides/general/*`, `/guides/swap/*`, `/guides/perpetual-exchange/*`, `/guides/jlp/*`, `/guides/limit-order/*`, `/guides/dca/*`, `/guides/onboard/*`, `/guides/jupsol/*`, `/guides/apepro/*`, `/guides/jupiter-lock/*`) -> the docs.jup.ag equivalent (`https://docs.jup.ag/user-docs/...`, external destinations); (3) paths guessed by AI agents on the current tree (`/swap/get-order`, `/swap/v2/order`, `/ultra/shield`, `/perps/fees`...) -> the page they meant. Plus `/changelog/:slug*` -> the dev-platform changelog. Explicit rules precede their wildcard. ⚠️ `/ultra-api/*` -> `/ultra/*` must be repointed when BUILD-811 redirects `ultra/*` to Swap v2, or `check-redirects.js` will flag chains |
| `/docs/:slug*` | `/:slug*` | 2026-10-02 | Double-prefix cleanup (BUILD-894, PR #959): visitors and agents request `developers.jup.ag/docs/docs/<page>` (2,471 views in 90 days, `/docs/send` alone 2,425). Mintlify matches redirects against the path without the `/docs` base path, which is why every other redirect source in this file is unprefixed; this rule therefore only ever sees the doubled form. Shipped in its own PR so it could be verified alone in production |
| `/portfolio`, `/portfolio/jupiter-positions`, `/portfolio/positions`, `/portfolio-api`, `/data-api`, `/api-reference/portfolio/{get-positions,get-staked-jup,get-platforms}` | `/get-started` | 2026-10-08 | Public Portfolio API (v1) removed (BUILD-915). No public replacement to point at, so all eight paths land on Get Started instead of 404ing. `/portfolio-api`, `/portfolio/positions` and `/data-api` were themselves added in PR #958 (dead URLs still receiving traffic), so they are repointed rather than deleted. Exact sources only — a `/portfolio/:slug*` wildcard would shadow the hidden v2 pages |
| `/terms-of-use` | `/legal/terms-of-use` | 2026-11-30 | Dead URL still receiving traffic: 13 hits returning 404 in the last 21 days (Mintlify analytics). Matches the existing `/misc/terms-of-use` redirect |
| `/jup-terminal` | `/tool-kits/plugin` | 2026-11-30 | Dead URL still receiving traffic: 18 hits returning 404 in the last 21 days (Mintlify analytics). Matches the existing `/terminal` redirect |
| `/ultra/referral-program` | `/tool-kits/referral-program` | 2026-11-30 | Dead URL still receiving traffic: 4 hits returning 404 in the last 21 days (Mintlify analytics). Matches the existing `/referral-program` redirect |
| `/resources/rate-limits` | `/portal/rate-limits` | 2026-11-30 | Dead URL still receiving traffic: 3 hits returning 404 in the last 21 days (Mintlify analytics). Matches the existing `/rate-limits` redirect |
| `/plugin` | `/tool-kits/plugin` | 2026-12-08 | Dead URL still receiving traffic: 7 hits returning 404 in the last 30 days (Mintlify analytics). Matches the existing `/terminal` redirect |
| `/tokenomics/jup-token` | `https://docs.jup.ag/user-docs/more/jup-token` | 2026-12-08 | Dead URL still receiving traffic: 6 hits returning 404 in the last 30 days (Mintlify analytics). Old Docusaurus tokenomics page deleted in the Mintlify takeover (#740). Matches the existing `/jup-token` redirect |

### [2026-04-06] Hidden pages for private integrator docs
**Status:** implemented
**Scope:** new-section
**Files affected:** `swap/multisig.mdx`
**Linear issue:** DEVREL-165

**Context:** Private integrator docs lived in Notion, outside the docs repo. No PR review, inconsistent formatting, no path to graduate into public docs.
**Decision:**
- Use Mintlify `hidden: true` frontmatter for private integrator docs
- Place hidden pages flat under their product section (e.g. `/swap/multisig`, `/swap/submit`), not in a separate `/integrations/` or `/partners/` directory
- Do NOT add hidden pages to `docs.json` navigation
- Hidden pages are excluded from llms.txt by the generator script (it walks the nav tree, hidden pages aren't in it)
- Use generic titles that can accommodate future expansion (e.g. "Multisig Swap" not "Squads Integration") while being specific in the body content
**Rationale:** Flat placement means graduation to public requires only removing `hidden: true` with no URL change. Generic titles avoid path renames if support expands to other protocols. Mintlify's hidden page feature handles nav/search/SEO exclusion automatically.
**Alternatives considered:** `/swap/partners/*` prefix — rejected because it creates a URL migration problem when features graduate to public. `/swap/integrations/*` — same issue.

### [2026-04-07] Move /submit to product-neutral path with dedicated API reference
**Status:** implemented
**Scope:** folder-structure | navigation | new-section
**Files affected:** `transaction/submit.mdx`, `api-reference/transaction/submit.mdx`, `openapi-spec/transaction/transaction.yaml`, `docs.json`, `swap/index.mdx`, `swap/build/index.mdx`
**Linear issue:** DEVREL-166

**Context:** `/submit` was originally nested under `swap/submit.mdx` during DEVREL-165 (as a hidden page). When making it public, the API endpoint was placed at `api.jup.ag/tx/v1/submit` (not under `/swap/v2/`), and the endpoint accepts any signed Solana transaction, not just swaps. Nesting it under `/swap/` contradicted both the API path and the product scope.
**Decision:**
- Docs page at `transaction/submit.mdx` (URL: `/transaction/submit`), aligning with the `tx/v1` API namespace
- Still appears in the Swap sidebar under "Build Custom Transactions" group (primary discovery path for now)
- Dedicated OpenAPI spec at `openapi-spec/transaction/transaction.yaml` with server `api.jup.ag/tx/v1`
- API reference page at `api-reference/transaction/submit.mdx`, added to Swap API Reference group
- Mintlify's docs.json decouples file path from sidebar placement - the page can be cross-referenced from multiple sidebars later (Trigger, Recurring, etc.) without moving the file
**Rationale:** The docs path should reflect the product scope, not the discovery context. `/transaction/submit` is product-neutral and won't need a redirect when other products reference it. Keeping it in the Swap sidebar preserves the current primary discovery path.
**Alternatives considered:**
1. `/submit` at repo root - too generic, no namespace for future transaction endpoints.
2. Keep at `/swap/submit` - contradicts the API path and the endpoint's product-neutral scope. A non-swap developer wouldn't look under `/swap/` for transaction submission.

### [2026-04-16] Reframe swap overview as Meta-Aggregator vs Router
**Status:** implemented
**Scope:** navigation | folder-structure | redirect
**Files affected:** `swap/index.mdx`, `swap/order-and-execute.mdx`, `swap/build/index.mdx`, `swap/fees.mdx` (deleted), `swap/routing/index.mdx` (deleted), `swap/build/common-instructions.mdx` (renamed from other-instructions), `swap/migration/` (split into 3 pages), `docs.json`
**Linear issue:** PR #884

**Context:** The swap overview lacked a clear framing for the two integration paths. Developers had to piece together the relationship between `/order`, `/build`, `/execute`, and `/submit` across multiple pages. Fees and routing were standalone pages that fragmented the narrative.
**Decision:**
- Reframe overview around two paths: **Meta-Aggregator** (`/order` + `/execute`) and **Router** (`/build` + `/submit`)
- Absorb `swap/fees.mdx` into `order-and-execute.mdx` and `build/index.mdx` (fees are path-specific)
- Absorb `swap/routing/index.mdx` into `swap/index.mdx` (routing context belongs in overview)
- Rename "Metis Router" to just "Router" in most contexts (Metis mentioned only when explaining internals)
- Rename `other-instructions.mdx` to `common-instructions.mdx` with redirect
- Split monolithic `migration.mdx` into 3 profile-targeted pages: `metis-to-build`, `metis-to-meta-aggregator`, `ultra-to-order`
- Reorganise sidebar: Swap (overview), Meta-Aggregator (order-and-execute + API refs), Router (build + submit + API refs), Advanced, Routing Integration, Guides, Migration
**Rationale:** Two clear paths reduce decision fatigue. Absorbing fees and routing eliminates page-hopping for core concepts. Profile-targeted migration pages let developers find their specific upgrade path without reading irrelevant content.
**Migration notes:** Redirects added for `swap/fees` → `swap/order-and-execute`, `swap/routing` → `swap`, `swap/build/other-instructions` → `swap/build/common-instructions`.

### [2026-07-09] Document transaction submission against tx.jup.ag (Solana JSON-RPC)
**Status:** implemented
**Scope:** content | api-reference
**Files affected:** `transaction/submit.mdx`, `api-reference/transaction/submit.mdx`, `openapi-spec/transaction/transaction.yaml`, `swap/index.mdx`, `portal/rate-limits.mdx`, `portal/faq.mdx` (changelog entry dropped — docs changelog moved to the blog, see [2026-07-07])
**Source:** `jup-ag/beam` (Beam v2), Slack thread with Kyle/Groovie/Sayantan

**Context:** Beam v2 exposes a direct Solana JSON-RPC endpoint at `https://tx.jup.ag` that implements `sendTransaction`. The team wants to promote it as the primary transaction landing path over the REST `POST api.jup.ag/tx/v1/submit`, which no external integrators currently use. The REST endpoint still works.
**Decision:**
- `transaction/submit.mdx` leads with `tx.jup.ag`: point any Solana client (`@solana/web3.js` `Connection` or `@solana/kit`) at it, authenticate with the `x-api-key` header, call `sendTransaction`
- Document it as send-only (only `send*` methods) so integrators keep their own RPC for blockhash and confirmation
- Keep the tip requirement and the 16 tip receiver accounts unchanged (verified in the beam source)
- Reshape the OpenAPI spec from a REST body to the JSON-RPC envelope; keep the legacy REST endpoint mentioned in a `<Note>` rather than deleting it
- Endpoint auth verified by live probe: no `x-api-key` = keyless (allowed), invalid key = `401`
**Rationale:** A one-line endpoint change (set RPC URL to `tx.jup.ag`) is the lowest-friction integration story and matches how the product is now built. Keeping the legacy REST endpoint documented as a `<Note>` avoids breaking the (unused but live) path while steering new integrations to the RPC endpoint.
**Resolved (Kyle / groovie, 2026-07-09):**
- Methods: advertise ONLY `sendTransaction`. `sendJitoBundle` is internal-teams-only; `sendAndConfirmTransaction` is scheduled for deprecation. Docs updated.
- Auth: `tx.jup.ag` will require an API key (not keyless). Keyless advertising removed from the docs; `security` in the OpenAPI made required.
- Rate limits: a single limit across all tiers (anti-abuse only, generous), API key required. Exact number not set yet, so the docs describe the model without a number. The tiered 20/50/100 bucket in `quota.toml` is for the api.jup.ag REST paths only. `portal/rate-limits.mdx` and `faq.mdx` no longer document any transaction-submission bucket (2026-07-16, anmol): the legacy `/tx/v1/submit` row was removed because that endpoint is being deprecated, and no rate limit is confirmed for `tx.jup.ag` (Kyle/groovie haven't stated a number). Rather than document a soon-to-be-legacy or an unconfirmed number, transaction submission is left out of the rate-limit docs entirely. The `/swap/v2/execute` bucket row is unaffected.
- Analytics/logs: confirmed the dev platform will surface transaction-landing analytics/logs (Beam telemetry → ClickHouse). Docs follow-up on `portal/analytics` + `portal/logs` deferred until the submit-page UI ships.

**Still open:**
1. Whether the `Swap` API-key permission covers the `tx.jup.ag` host. `portal/api-keys.mdx` line left unchanged pending confirmation.
2. Credits/metering on `tx.jup.ag` (docs say zero credit cost; unverified since it bypasses the gateway's credit metering).
3. `tx.jup.ag`'s exact rate-limit number.
4. Deprecation timeline for the REST `POST /tx/v1/submit`.
5. Publishing timing: Kyle wants to advertise `sendTransaction` now; groovie wants to hold until internal-team migration and all integrations work. PR should not merge until aligned.
6. Follow-up: update the `/build` code examples in `swap/build/index.mdx` and the mention in `swap/quote-and-swap.mdx` once `tx.jup.ag` is confirmed GA.
7. RESOLVED (groovie, 2026-07-13): `swqosOnly` is shipped; re-added with a "Tips and fees" section (Jupiter tip flat/required, priority fees when congested, Jito tip depends on `swqosOnly`). Kyle's sign-off on the tip economics was still pending when groovie posted it.

### [2026-07-10] Move transaction submission out of Swap into a "Transaction Landing" section
**Status:** implemented
**Scope:** navigation
**Files affected:** `docs.json`
**Linear issue:** DEV-328 (seeds YY's broader "transactions and landing" section)

**Context:** `/transaction/submit` documents `tx.jup.ag`, a product-neutral landing endpoint that accepts any signed transaction, not just swaps. It was nested under Docs > Swap > Router as a discovery convenience (see [2026-04-07]), but it isn't swap-specific. YY raised making it a dedicated section and anmol agreed it should live outside Swap.
**Decision:** Add a new Docs-tab `menu` item "Transaction Landing" (sibling to Swap, Lend, etc.) and move `transaction/submit` + `api-reference/transaction/submit` into it, out of the Swap "Router" group. Supersedes the [2026-04-07] "keep in the Swap sidebar for now" placement.
**Rationale:** Landing is cross-cutting (any transaction, not just swaps). A dedicated section is the home for DEV-328's planned content (transaction types, landing optimisation, Beam, glossary); this seeds it with the submit page for YY to expand.
**Alternatives considered:** Keep under Swap/Router (rejected: not swap-specific). A new top-level tab (rejected: products are `menu` items under the Docs tab, not tabs).
**Migration notes:** Nav-only. URLs unchanged (`/transaction/submit`, `/api-reference/transaction/submit`), so no redirects needed and cross-links are unaffected. The Docs-tab `menu` was also reordered to `Swap, Tokens, Price, Prediction, Transaction Landing, Lend, Trigger, JupUSD, Recurring, More` (anmol-directed): high-traffic products first, Transaction Landing placed next to the swap/price cluster it's most used with. Item contents unchanged — order only.

### [2026-07-07] Changelog consolidated on the Developer Platform blog
**Status:** implemented
**Scope:** navigation | redirect
**Files affected:** `docs.json`, `changelog/index.mdx` (deleted), `AGENTS.md`/`CLAUDE.md`, `llms.txt`
**Linear issue:** DEV-595 (sub-issues DEV-717 blog backfill, DEV-718 docs redirect)

**Context:** Two changelogs existed: the docs Changelog tab (`changelog/index.mdx`) and the Developer Platform site's changelog (`developers.jup.ag/changelog`). The blog has far more visibility and sits alongside the platform, and dual-maintenance guaranteed drift.
**Decision:** The blog is the single changelog home. All docs changelog history (Jan 2025 – Jun 2026) was backfilled as one post per month (`/changelog/YYYY-MM` URLs, content in `web/content/changelog/`) in the `developer-platform` repo. The docs Changelog tab became an external `href` to `https://developers.jup.ag/changelog`, `changelog/index.mdx` was deleted, and a `docs.json` redirect sends `/changelog` to the external URL. No Cloudflare rule (judged unnecessary complexity for one URL). Caveat: Mintlify's schema only documents internal paths as redirect destinations, so the external redirect must be verified in prod after deploy; if it does not work, fall back to a hidden stub page at `changelog/index.mdx` linking out.
**Rationale:** One source of truth, more visibility, and a standardised monthly format (breaking changes first, per-product sections, "WTM" explanations, modelled on the solana_devs changelog and Linear's changelog method). The format is codified in `developer-platform` `web/content/changelog/_template.mdx` and `web/content/blog/README.md`.
**Alternatives considered:** (1) Keep the docs page as a frozen archive with the tab linking out — rejected, two URLs for one concept. (2) Cross-post to both — rejected, guaranteed drift.
**Migration notes:** Existing `/updates → /changelog` redirects in `docs.json` kept (they chain into the new `/changelog` external redirect). New changelog entries go to the `developer-platform` repo; see the Changelog section of `AGENTS.md`. llms.txt keeps a signpost: the generator emits a `## Developer Platform` footer section (changelog, portal, blog) with a preamble telling agents these are human-facing browser pages with no machine-readable version yet, so agents hand the user the link instead of fetching. Update that preamble if the platform site ever ships an llms-friendly changelog.
