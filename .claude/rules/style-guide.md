# Style Guide — Jupiter Developer Docs

This is the living style guide for all content in the Jupiter docs repo.
Update this file whenever a style decision is made or a pattern is established.

## Voice

- **Direct.** Lead with what the developer needs. Skip throat-clearing intros.
- **Precise.** Use exact terms. Don't say "send a request" when you mean "POST to /ultra/v1/execute".
- **Confident.** State things plainly. "Ultra Swap handles slippage automatically" not "Ultra Swap can help manage slippage".
- **Respectful of time.** Assume the reader is mid-build and wants to get back to their code.
- **AI-friendly.** Clear, unambiguous sentence structure so both humans and AI systems can parse content correctly.

### Tone

Technical but approachable. Professional and precise, not cold or overly formal. Aim for the voice of a knowledgeable colleague explaining something clearly, not a marketing page or an academic paper.

## Terminology

### Always Use (Canonical Names)

| ✅ Use this           | ❌ Not this                               | Notes                                    |
|-----------------------|------------------------------------------|------------------------------------------|
| Ultra Swap API        | Ultra API, Ultra Swap                    | Full product name in first mention, then "Ultra" is OK |
| Metis Swap API        | Metis API, Metis Swap                    | Don't call it "legacy" in docs — still supported |
| Jupiter               | Jup, jup.ag                              | Always "Jupiter" in prose. "jup.ag" only for URLs |
| Developer Platform    | Portal, Dev Portal, Dashboard            | Full name first, then "Portal" is OK     |
| API key               | api key, API Key, apiKey                  | Lowercase "key" in prose, camelCase only in code |
| Solana                | SOL (when referring to the chain)         | "SOL" only for the token                 |
| Swap API          | Unified Swap API, Swap V2             | "Swap API" in prose. Use "V2" only when contrasting with V1 |
| `/order`          | order endpoint, order API              | Always backtick the path in prose              |
| `/build`          | build endpoint, build API              | Always backtick the path in prose              |
| `/execute`        | execute endpoint, execute API          | Always backtick the path in prose              |
| `/submit`          | submit endpoint, submit API            | Legacy name. Transaction submission is now `sendTransaction` on `https://solana.mainnet.jup.ag` (say that, not "`/submit`"). `tx.jup.ag` and `api.jup.ag/tx/v1/submit` are being retired. Docs page at `/transaction/submit` |
| Meta-Aggregator    | meta aggregator, MetaAggregator        | The `/order` + `/execute` integration path. Capitalised, hyphenated. |
| Router             | Metis Router (in most contexts)        | The `/build` + `/submit` integration path. Say "Router" in prose, mention Metis only when explaining what the Router uses under the hood. |

### Product-Specific Terms

| Term                        | Definition / Usage                                                |
|-----------------------------|-------------------------------------------------------------------|
| Juno                        | Jupiter's liquidity engine (multi-source aggregation, self-learning) |
| Metis                       | Jupiter's onchain routing engine for DEX integrations. API router value: `metis`. Do not use "Iris" (legacy name). |
| JupiterZ                    | RFQ system: routing engine in the Meta-Aggregator, standalone API at `api.jup.ag/swap/v2/jupiterz`, and MM integrations (webhook V1, streaming V2) |
| Jupiter Beam                | Transaction landing infrastructure (sub-second)                   |
| RTSE                        | Real-Time Slippage Estimator — always define on first use per page |
| Dynamic Rate Limits         | Rate limits that scale with swap volume — not "auto-scaling limits"|
| Lite API / Dynamic API      | Do NOT use `lite-api.jup.ag` anywhere (YY, 2026-08-14). All URLs use `api.jup.ag` |

### Words to Avoid

| ❌ Avoid              | ✅ Use instead              | Why                                      |
|-----------------------|-----------------------------|------------------------------------------|
| simply, just, easy    | (remove or rephrase)        | Dismissive if the reader is struggling   |
| please                | (just state the action)     | Docs aren't requests — "Run X" not "Please run X" |
| leverage              | use                         | Corporate jargon                         |
| utilize               | use                         | Same                                     |
| in order to           | to                          | Unnecessary words                        |
| it should be noted    | (just state the thing)      | Filler                                   |
| as mentioned above    | (link to the section)       | Pages are non-linear — readers jump in   |
| click here            | (use descriptive link text) | Bad for accessibility and scanning       |
| em dash (—)           | colon, comma, period, or restructure | **Never use em dashes.** They read as AI-generated. Use a colon for explanations, a comma for light pauses, a period for separate thoughts, or restructure the sentence. |
| dApp, dapp, DApp      | app, application, website     | Avoid web3 jargon, use plain language   |
| ship (as in "when you ship a key") | use, run, expose, put in | "Ship" reads as AI filler in most contexts. Describe the concrete action. |
| blast radius, attack surface, public surface | what actually happens ("a leaked key can only call those APIs") | Vague jargon. Say the literal effect. |
| before it ever counts against your plan, at a glance, observable after the fact, seamlessly | (delete or say it plainly) | Flourish phrases that add no information. Engineers want the plain fact. |
| rhetorical triplets ("block X, restrict Y, and rate-limit Z before…") | a plain list or shorter sentence | Three-part "marketing rhythm" sentences read as AI slop. |
| hammering, slop, supercharge, unlock (figurative) | sending too many requests, etc. | Informal or hype verbs. Use neutral engineer English. |

## Formatting Conventions

### Headings

- **H1:** Page title only (set in frontmatter `title:`, never in body)
- **H2:** Major sections within a page
- **H3:** Subsections — use sparingly, max 2 levels deep
- **Never skip levels** (no H2 → H4)
- **Headings are statements, not questions.** "Configure your API key" not "How do I configure my API key?"

### Code

- Inline code (`backticks`) for: endpoint paths, parameter names, function names,
  file names, terminal commands, values, mint addresses
- Code blocks for: anything ≥ 2 lines, complete examples, request/response payloads
- Always specify language in fenced code blocks: ```typescript, ```json, ```bash
- **TypeScript is the default language** for code examples
- If showing multiple languages, use Mintlify's `<CodeGroup>`:

````mdx
    <CodeGroup>
    ```typescript TypeScript
    // example
    ```
    ```python Python
    # example
    ```
    </CodeGroup>
````

### API Endpoints

Always format endpoints as:

```
METHOD https://full-url.jup.ag/path
```

Not just `/path`. Developers copy-paste from docs — give them the full URL.
Always use `api.jup.ag` (or the product host, e.g. `tx.jup.ag`). Never use `lite-api.jup.ag` (YY directive, 2026-08-14).

### Parameters and Responses

Use Mintlify's `<ParamField>` and `<ResponseField>` for structured API docs.
For quick inline references, use tables:

```mdx
| Parameter    | Type     | Required | Description                    |
|-------------|----------|----------|--------------------------------|
| `inputMint` | `string` | Yes      | Mint address of the input token |
```

### Callouts

Use sparingly. If everything is a callout, nothing is.

- `<Tip>` — Helpful shortcut or best practice
- `<Note>` — Important context that's easy to miss
- `<Warning>` — Will break things or cost money if ignored
- `<Info>` — Background context, not critical

**Rule of thumb:** Max 2 callouts per page. If you need more, the content
structure needs rethinking or ask human for permission.

### Links

- Internal links: use relative paths (`/docs/ultra` not `https://developers.jup.ag/docs/ultra`)
- External links: always use full URLs
- Link text should describe the destination: "see the [Ultra API reference](/api-reference/ultra)" not "[click here](/api-reference/ultra)"

## Page Patterns

### API Product Page (e.g., Ultra Swap overview)

```
1. One-line description of what it does
2. Why you'd use this (2-3 sentences, tied to developer outcomes)
3. Quick start code example (complete, runnable)
4. Key features / capabilities (brief)
5. Links to detailed pages (API reference, guides, related tools)
```

### Guide Page (e.g., "Integrate Ultra in 10 minutes")

```
1. Goal statement: "By the end of this guide, you'll have X"
2. Prerequisites (API key, dependencies, etc.)
3. Steps — numbered, each with a code block and brief explanation
4. Complete working example at the end
5. Next steps / related guides
```

### Concept Page (e.g., "How routing works")

```
1. What this concept is and why it matters (1 paragraph)
2. How it works (diagrams welcome)
3. Key details developers need to know
4. How this affects their integration
5. Links to relevant API reference or guides
```

## Content Quality Bar

Before considering any page done:

- A developer with no Jupiter context can understand what the page is about from the title + first paragraph
- Every code example can be copied and run (with their own API key / wallet)
- The `description` frontmatter field is a real sentence, not just the title repeated
- The `llmDescription` frontmatter field is a descriptive and detailed sentence, not just the description repeated
- No acronyms used without definition on first use per page (RTSE, RFQ, MEV, etc.)
- The page answers "what", "why", and "how" — even if briefly

## Decisions Log

Record style decisions as they come up so we stay consistent.

Format: `- [YYYY-MM-DD] Decision: rationale`

- [2026-02-26] Tone set to "technical but approachable": professional and precise, not cold or overly formal. No em dashes for asides.
- [2026-03-09] API guide code examples should cover the full lifecycle (e.g. quote → build → sign → send) and include error handling at each stage, not just the happy path. Developers copy code from guides directly.
- [2026-03-09] When documenting API response schemas, always verify examples against the live API. OpenAPI specs can drift from actual responses, especially for newer APIs.
- [2026-03-10] Frontmatter is YAML, body is markdown: escaping rules differ. Markdown-specific escaping (e.g. `\$` for LaTeX prevention) must NOT be used in YAML frontmatter strings (`title`, `description`, `llmsDescription`) because YAML only recognizes its own escape sequences (`\n`, `\t`, `\\`, `\"`). Using `\$` in frontmatter causes a Mintlify parse error. In the markdown body, `$` must be escaped as `\$` to prevent LaTeX rendering (e.g. `\$300` not `$300`).
- [2026-03-10] OpenAPI security schemes: separate array items = OR, same object = AND. For endpoints requiring both API key and Bearer auth, use `- ApiKeyAuth: []\n  BearerAuth: []` (same item), not separate items.
- [2026-03-10] V1 collapsed dropdown pattern: use `"expanded": false` on the group in `docs.json` nav (same pattern as Metis Swap in Ultra docs).
- [2026-03-10] API reference overview pages should list endpoints grouped by category with `<CardGroup>` cards linking to each endpoint (see Prediction API as reference pattern).
- [2026-03-10] Code examples for transaction signing should use actual imports (`VersionedTransaction` from `@solana/web3.js`, `bs58`) not placeholder functions like `deserializeTransaction()`.
- [2026-03-12] Lend terminology: use "Earn" (not "Supply" or "Lending") for the deposit side, "Borrow" for the vault/debt side. Matches product UI naming.
- [2026-03-12] SDK named parameters: when documenting SDK functions, always show the named-parameter form (`{ connection, signer, asset, amount }`) not positional args. Positional forms are error-prone and not how the SDK is designed.
- [2026-03-12] Import Private Key pattern: use base58 decode (`bs58.decode(privateKey)` with `Keypair.fromSecretKey`), not file-read from JSON. Browser wallets export base58 strings.
- [2026-03-17] Swap V2 code examples always show both @solana/kit and @solana/web3.js in `<CodeGroup>` tabs, with kit listed first. Prerequisites (imports, types, helpers) go in a collapsible `<Accordion>` to keep the main example clean.
- [2026-03-19] When `/build` returns ALT data (`addressesByLookupTableAddress`), never make RPC calls to resolve ALTs. Construct lookup table objects locally from the response data. Both kit and web3.js examples should use a `transformALTs` helper for consistency.
- [2026-03-19] For @solana/web3.js `AddressLookupTableAccount` construction: `compileToV0Message` only uses `key` and `state.addresses`. Other state fields (`deactivationSlot`, `lastExtendedSlot`, `lastExtendedSlotStartIndex`) are TypeScript requirements only. Encapsulate in a helper rather than exposing placeholder values in the main code example.
- [2026-04-07] `/submit` is a product-neutral endpoint at `api.jup.ag/tx/v1/submit`. Always use the full API URL in code examples (`https://api.jup.ag/tx/v1/submit`), not a `BASE_URL` variable. The docs path is `/transaction/submit`. In prose, reference as `/submit` with backticks.
- [2026-04-07] RTSE terminology: always use "RTSE" or "Real-Time Slippage Estimator". Never use "dynamic slippage" or "auto slippage" — these were legacy names that are no longer used.
- [2026-04-07] Docs file path does not need to mirror the API URL path. Mintlify's docs.json decouples sidebar placement from file location. A page can live at `transaction/submit.mdx` but appear in the Swap sidebar. Choose file paths based on product scope, not discovery context.
- [2026-04-16] Swap API overview uses "Meta-Aggregator" and "Router" as the two integration paths. "Meta-Aggregator" = `/order` + `/execute` (Jupiter handles everything). "Router" = `/build` + `/submit` or own RPC (integrator builds the transaction). Use these terms consistently in swap docs.
- [2026-04-16] When absorbing a standalone page into another page, delete the original and add a redirect. Done for `swap/fees.mdx` (absorbed into order-and-execute and build) and `swap/routing/index.mdx` (absorbed into overview). Keeps URL space clean.
- [2026-04-16] British English spelling for docs prose (e.g. "randomise", "optimise", "colour"). Do not Americanise existing British spellings.
- [2026-06-17] Write in plain engineer English. Before showing any page, scan the prose for (1) em dashes, (2) the AI-slop phrases in the Words to Avoid table ("ship", "blast radius", "before it ever counts against your plan", "at a glance", rhetorical triplets). Prefer the concrete action and the literal effect over flourish. "An API key used in a client the user controls is not private" beats "When you ship a key, that key is no longer a secret".
- [2026-06-21] Fee settlement / rev-share docs use abstract placeholders for the integrator/Jupiter split (`y%` integrator, `x%` Jupiter, `y = 100 − x`; `F bps` for the total), never concrete bps or split ratios (no "85/15", no "100 bps" example). Splits are negotiated per-integrator and Jupiter aims to maximise its share, so a concrete example would anchor integrators to a number that may be lower than what is actually charged. Keep the split illustration general (e.g. `y/100 × F`).
- [2026-07-02] Diagrams use Mermaid (```mermaid code blocks, rendered natively by Mintlify), not ASCII art. First used on `lend/dex/index.mdx` (YY request). Port ASCII diagrams from upstream sources to Mermaid.
- [2026-07-02] Lend AMM naming: the product is the **Lend AMM** ("Jupiter Lend AMM" only where the Jupiter context isn't already established). Nav group "Lend AMM"; page titles "AMM Overview", "AMM SDK", "AMM APIs", "AMM CPI Integration", "AMM Errors". In prose, the on-chain program is the "AMM program" and program-address tables say "Lend AMM" / "Jupiter Lend (AMM)". Never say "DEX program" or explain AMM-vs-DEX naming (YY: too confusing). "dex"/"Dex" survives ONLY in literal code identifiers: `Dex` account, `DexMetadata`, `dex_id`, `DexOperation`, `Dex*` error names, `["dex", ...]` seeds, the `@jup-ag/lend/dex` subpath, and file paths (`lend/dex/`). IDL link: https://solscan.io/account/jupZ4m2GqUCJ5iueMfzQf8khFfH31d4XAQt3RzCT9Vd#programIdl
- [2026-07-09] Transaction submission is documented against the `tx.jup.ag` Solana JSON-RPC endpoint (`sendTransaction`), not the REST `POST api.jup.ag/tx/v1/submit` (which still works, treated as legacy). Code examples point a Solana client (`Connection` for web3.js, `createSolanaRpcFromTransport` for kit) at `https://tx.jup.ag` with the API key in the `x-api-key` header, and note it is send-only (keep your own RPC for blockhash and confirmation). Supersedes the [2026-04-07] REST-URL guidance below.
- [2026-08-14] Never use `lite-api.jup.ag` anywhere (YY: "this is WRONG. no longer use this anywhere"). All endpoint URLs, code examples, and OpenAPI servers use `api.jup.ag`. Supersedes the old "Lite URL as default" rule. Existing lite-api mentions on untouched pages are cleanup candidates, not precedent.
- [2026-08-14] JupiterZ naming (BUILD-812): the Swap-menu group for the standalone integrator API is "JupiterZ (RFQ)"; the docs page title is "Order & Execute" (mirrors the Meta-Aggregator page naming; YY chose it over "Overview"/"JupiterZ API" 2026-08-17). In prose, call the product the "JupiterZ API". The sibling Router nav group was renamed "Metis (Onchain Router)" for parallel engine-first labels (YY; "AMM Router" rejected, collides with AMM-integrator and Lend AMM naming). Nav labels only: prose keeps "Router" for the integration path per the existing rule. MM integration pages are "Webhook Integration (V1)" and "Streaming Integration (V2)" under the nested nav group "Integrate MM into JupiterZ (RFQ)". V1/V2 here are CONCURRENT variants (both live, integrate with either or both), not the unmaintained-version pattern; never mark V1 unmaintained while it runs.
- [2026-08-14] Integrator-facing Metis routing pages say "AMM", not "DEX" (YY, BUILD-812): page title "Integrate AMM into Metis", nested nav group "Integrate AMM into Metis". "DEX" survives in code identifiers only (see the 2026-08-25 slug entry: the file path is now `swap/routing/amm/integration`).
- [2026-08-25] Routing-integration URL slugs are version-scoped and product-scoped (BUILD-812): `swap/routing/amm/*` for Metis AMM integration (`amm/integration`, `amm/market-listing`) and `swap/routing/rfq/v{1,2}/*` for JupiterZ MM integration (`rfq/v1/overview`, `rfq/v1/webhook-api`, `rfq/v1/quoting`, `rfq/v1/settlement`, `rfq/v2/streaming`). Chosen so future versions/pages slot in without URL changes (V3 → `rfq/v3/*`). The V1 webhook page was split into a landing ("Webhook Integration (V1)") plus "Webhook API", "Quoting and fills", and "Settlement and special cases"; V2 stays one page ("Streaming Integration (V2)"). All old slugs (`dex-integration`, `market-listing`, `rfq-integration`, `rfq-streaming`) redirect to the new URLs.
- [2026-09-24] Page titles are unique site-wide and carry their product (BUILD-807/808). `title` renders as `<title>`, H1, og:title and the llms.txt label, so it must identify the page without the sidebar: `Create Order (Trigger API)`, `Get Positions (Portfolio API)`, `Earn Positions`. Pattern: guide pages `Action (Product)`, API reference pages `Action (Product API)`, unmaintained versions `Action (Product V1)` / `Action (Product V1 API)`. Keep the sidebar short with `sidebarTitle` (the old short title) whenever the new `title` is longer. Product landing pages are named for the search intent, not "Overview"/"About X": `Solana Swap API`, `Solana Price API`, `Solana Token API`, `Prediction Market API`, with `sidebarTitle` keeping the nav label. Never set `og:title`, `twitter:title`, `description` or `og:description` in `docs.json` `seo.metatags`: global values override every page (that is what rendered "Jupiter Developers" as the `<title>` of all 233 pages until 2026-09-24). Site name is `Jupiter Developers`, so titles render as `Page Title - Jupiter Developers`.
- [2026-10-06] Product landing page pattern (BUILD-799, first applied to `swap/index.mdx`): (1) first paragraph says what the API is, which host it lives on, who integrates it and what one call returns, with no Jupiter context assumed; (2) `## Quick start` with a request that runs without an API key or wallet where the product allows it (keyless 0.5 RPS), plus a trimmed response; (3) `## Why integrate the <product> API`, as bullets or a card grid, each claim already documented on a linked page, no superlatives and no "best" claims in headings or card titles (BA/Anmol 2026-07-28: docs stay docs; a search-intent question such as "What is the best swap API?" may appear as a FAQ title as long as the answer makes no "best" claim); (4) `## How a <thing> works` as numbered steps per path; (5) existing reference tables kept; (6) `## Typical integrations` naming wallets, bots, AI agents, protocols with at least one link each; (7) `## FAQ` as an `<AccordionGroup>` of question-titled accordions (the Trigger page pattern), 8 to 12 entries, every answer sourced from an existing page and linking to it, written from real search and assistant questions, no JSON-LD. Headings outside the FAQ stay statements. (8) **Scope accuracy:** a claim that holds for one endpoint, path or provider is attributed to it, never stated as a property of the whole product, and where a product has more than one integration path the first paragraph names both. The first draft of `swap/index.mdx` described the Meta-Aggregator path (all routers compete, no RPC node, no transaction assembly) as if it were the whole Swap API, which is false for `/build`: Metis-only routing, raw instructions, you assemble and send the transaction. SEO framing never trades away which surface a fact belongs to. (9) **Order by reader intent, not by narrative:** orient, route, prove, then reference, then depth. Intro and the path cards, `## Quick start`, the existing reference tables, and only then the explanatory sections (`## Why integrate`, `## Typical integrations`, migration) with the FAQ last. Keep the preamble before the first reference table under about 300 words: a returning integrator must reach the tables without wading, while Google indexes the whole page and agents read the `.md` twin, so neither pays for the section order. Do not restate a step-by-step flow that a linked page already documents with code (the first draft of `swap/index.mdx` carried a `## How a swap works` whose steps were the same three headings as `swap/order-and-execute`); link to it instead.
- [2026-10-26] Lend Referral naming (BUILD-949): the product is **Lend Referral** (nav group "Lend Referral"). Page titles name the product inside the wording, not as a "(Lend Referral)" suffix: "Lend Referral Fees and Yield", "Manage Your Lend Referral Wrapper" (user call on PR #984: the parenthetical read as clutter in the H1). This still meets the 2026-09-24 rule that titles are unique and carry their product; `sidebarTitle` keeps the short label, never "Referral Program" on its own, which is the swap product at `tool-kits/referral-program`. Its share token is the **xToken**; a partner's instance is a **wrapper**. Say **jlToken** for the Earn receipt token, in prose and in code: the SDK uses jlToken names too (`jlTokenMint`, `depositJLToken`). Never mention fToken, the program's internal name (user directive on PR #984), and name instructions by the SDK's camelCase names, not the program's snake_case ones.
- [2026-12-17] Transaction submission is documented as `sendTransaction` on `https://solana.mainnet.jup.ag` with an API key and no tip (BUILD-984). Never present a Jupiter tip as required, never name Beam in Swap V2 or Ultra copy (say "Jupiter's transaction landing infrastructure"), and make no MEV-protection or privacy claim for this path. Every example that sends through it simulates first, because the endpoint runs no preflight. Supersedes the [2026-07-09] `tx.jup.ag` entry.
