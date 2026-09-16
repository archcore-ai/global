---
title: "Size Caps and Automatic Decomposition, Measured on Four Corpora"
status: draft
tags:
  - "architecture"
  - "concepts"
  - "docs-style"
---

## Goal

Decide whether the size caps compress an agent's context below what it needs, whether they should be relaxed, and whether the runtime should gain an instrument that decomposes one document into several of the same or different types. Measured on four corpora on 2026-09-15: a production repository (`example/monorepo`, 225 documents) and the three ecosystem repositories (`cli` 127, `plugin` 104, `global` 59).

## Questions

1. Do the caps cut or lose content in a real corpus?
2. Where does the corpus mass sit — in capped types or in uncapped ones?
3. What reaches the agent per turn, and does document size change that?
4. Should any cap be relaxed, and which caps should the other types carry?
5. Is an automatic decomposition instrument justified, and of which kind?

## Approach

Desk measurement on 2026-09-15, no spike. Ran the engine's own `PostToolUse` precision hook (`archcore hooks claude-code post-tool-use`, CLI 0.8.3) over every document of the four corpora and aggregated findings by kind and type; ran the `SessionStart` hook on each and the `PreToolUse` hook on the production repository and measured their payloads; computed body-size distributions per type, per corpus and combined (515 documents); read the injection ranking in `@cli/internal/advisory/code_alignment.go` and the caps in `@cli/templates/precision.go`. Sizes in tokens are chars ÷ 4.

## Findings

### Q1 — no content was lost to a cap; over-cap specs are over because of reproduction or foreign sections

- No trimming marker exists in any corpus (`+N more`, "part 2", "split"); the caps are advisory and every over-cap document was written, as `concepts/caps-decompose-over-truncate` clause 9 requires.
- Over-cap specs, all four corpora: production 7 (134–190 lines), `cli` 2 (414 and 301), `plugin` 3 (192, 128, 122), `global` 0. Their causes are the first two remedies of the caps rule, not a missing split: `captcha-controller.spec` pastes its TypeScript interface (8 fences); `plugin-architecture.spec` spends 107 of 192 lines on Surface reproducing structure; `global-sources.spec` carries Examples and Security Considerations sections the contract does not own (10 fences).
- `search-documents.spec` in `cli` is the one genuine cap case: one MCP tool, twelve numbered behavior areas, 414 lines under the legacy twelve-section form. Either the areas are separable sub-surfaces (rule 3 of `skills/_shared/spec-contract.md`, "Over the cap") or the tool is one contract that stays whole and reports its excess (rule 5); the engine's own corpus holds the test case for the split judgment.
- Where a split was done, it holds: the production `audioseries` family is 7 specs under 1 `prd` with `audioseries-card-contract.spec` as hub and `related` edges between parts.

### Q2 — the mass sits in uncapped types, in every corpus

| Corpus | docs | tokens | docs with findings | `related` share of edges | over-cap specs | dominant finding kinds |
|---|---|---|---|---|---|---|
| production | 225 | 712k | 166 (74%) | 564 / 643 (88%) | 7 | missing section 128, code block in doc 49, lexicon 28 |
| cli | 127 | 207k | 82 (65%) | 241 / 326 (74%) | 2 | body links 31, clause over 25 words 31, compound 20 |
| plugin | 104 | 180k | 26 (25%) | 479 / 599 (80%) | 3 | modal misuse 7, clause over 25 words 6 |
| global | 59 | 110k | 18 (31%) | 83 / 127 (65%) | 0 | clause over 25 words 8, compound 8 |

- Production: `doc` is 34% of 712,000 tokens, 36 of 89 docs exceed 120 lines, and 41 of the 45 largest documents are not specs. The largest `doc` (`promo-subscription-landing`, 571 lines) carries a test strategy, accepted risks, rejected review remarks, and 8 normative sentences — `spec`, `adr`, and `plan` content in a type with no cap, no ownership row, and no normative check.
- The ecosystem repositories show the same shape at smaller scale: `cli` docs reach 442, 425, and 357 lines with a doc median of 179 against a spec median of 69; `plugin` guides run 250–262 lines; `global` is the flattest (doc p90 114).
- Combined distribution, 515 documents:

| Type | n | median | p75 | p90 | max | Type | n | median | p75 | p90 | max |
|---|---|---|---|---|---|---|---|---|---|---|---|
| doc | 129 | 96 | 155 | 244 | 571 | plan | 18 | 97 | 150 | 228 | 419 |
| rule | 98 | 75 | 117 | 201 | 307 | task-type | 16 | 106 | 197 | 361 | 411 |
| adr | 89 | 43 | 57 | 90 | 161 | rnd | 15 | 47 | 78 | 88 | 459 |
| spec | 54 | 80 | 114 | 156 | 414 | rfc | 12 | 85 | 108 | 112 | 163 |
| idea | 39 | 53 | 86 | 134 | 287 | prd | 7 | 70 | 73 | 73 | 121 |
| guide | 35 | 121 | 213 | 253 | 384 | cpat 2, research 1; evidence, mrd, brd, urd, brs, strs, syrs, srs: 0 | | | | | |

- Eight of the 21 types have no document in any of the four corpora; the Sources and ISO tracks are unused. The finding mix separates the corpora by age, not by size: the production corpus trips template-shape checks that the ecosystem corpora rarely trip; the ecosystem corpora trip the newer line-form checks.

### Q3 — document size does not reach the agent; type does

- `SessionStart` recap is hard-capped at 4,096 characters: 916 to 1,245 tokens across the four corpora, titles and paths only, "… and N more" as the remainder marker, the relation count without edges.
- `PreToolUse` injection: at most 3 documents, 2,048 runes, titles and paths only — 105 to 113 tokens in both measured cases. Ranking is by longest matching directory prefix, then by type priority `rule 5, cpat 4, adr 3, spec 2, guide 1`; a type absent from the map "is not injected at all" — `@cli/internal/advisory/code_alignment.go`. `doc`, `plan`, `idea`, `prd`, `rnd`, `research` never reach the agent at edit time.
- Measured consequence: editing the file the 571-line `doc` cites by `@path` injected three other documents matched by a broader prefix and not the `doc` that describes the file; editing `captchaController.ts` injected its rule, adr, and spec.
- So the fear that caps make context "compressed and insufficient" is not what the data shows. Per-turn context is bounded by the hooks at ~1,100 tokens regardless of document size; what is insufficient is *reach*: a third of the production corpus, in `doc`, is invisible at the edit and reachable only through search. A large `doc` costs nothing per turn and delivers nothing per turn.

### Q4 — the spec cap stays; every other type needs a number and a sub-surface

- Relaxing 120 would legitimize the one thing most over-cap specs do — reproduce source or carry foreign sections — and the caps rule forbids answering a cap by raising the number alone. The one case that is neither, `search-documents.spec`, is the split judgment the rule already provides for.
- Today one type of 21 carries a body cap. The other engine limits are line-level: clause ≤ 25 words (`spec`, `rule`, ISO types), step ≤ 20 words (`guide`, `task-type`, `plan`), code block ≤ 5 lines for the architect-voice types only (`adr`, `rfc`, `doc`, `prd`, `idea`, `plan`, Sources, ISO), body ≥ 200 characters. `rule`, `guide`, `task-type`, `cpat` carry no code-block limit by design — the literal text is the artifact — and no body cap, and that is where the mass sits.
- Proposed advisory body caps, each with the sub-surface the caps rule requires; numbers from p75–p90 of the ecosystem corpora, the production corpus read as "what happens without a cap". [assumption] Every number below is a proposal; the constants belong in `@cli/templates/precision.go` beside `MaxSpecBodyLines`.

| Type | Cap | Sub-surface for a split | Usual cause over the cap |
|---|---|---|---|
| spec | 120 (exists) | independently consumable surface | pasted source; foreign sections |
| rule | 120 | one convention per rule (path or glob scope) | 20–34 Good/Bad code blocks — a tutorial; beyond two pairs → `guide` |
| doc | 150 | one table, registry, or glossary per doc; `##` sections as boundaries | mixed content kinds: `spec`, `adr`, `plan` inside a `doc` |
| guide | 150 | one procedure per guide | a runbook of several procedures |
| task-type | 150 | one task variant per task-type | two patterns in one walkthrough |
| plan | 150 | one plan per phase under an umbrella plan | tasks over 290 lines; foreign sections |
| adr | 100 | one decision per adr; over the cap → route, not split | a `spec` or `plan` inside the adr |
| rfc | 160 | design detail → draft `spec`; per-tool steps → `plan` | implementation lists carried in the proposal |
| idea | 100 | one concept | a `prd` or `rnd` in disguise |
| prd | 120, with the existing 40-line feature target | umbrella `prd` plus one per capability (the existing route) | product-level prd over many capabilities |
| rnd | 150 | by type: territory → `research`, materials → `evidence` | an rnd carrying its territory (max 459 measured) |
| research | 200 | one sub-territory per document, parts `related` | a growing Sources table |
| evidence | 60 | one material per document (existing rule) | raw material inside instead of locator and extract |
| cpat | 100 | one pattern | — |
| scenario, journey | 120 (`concepts/scenario-and-journey-types`) | the actor; one scenario per spec | — |
| mrd, brd, urd, brs, strs, syrs, srs | deferred | — | zero documents in four corpora; a number before an artifact contradicts `architecture/store-not-method-engine` |

- The ecosystem and production medians differ about twofold for the same type (doc 179 in `cli` against 63 in `plugin`; guide 250 against 42). One engine constant reports either noise in old corpora or nothing in new ones. [assumption] A per-project override upward in `settings.json`, reported when active, would fit "each repository holds its own numbers"; no such override exists today.

### Q5 — a decomposition instrument is justified, and its first kind is by type, not by size

- The dominant defect is mixed content kinds in one uncapped document, not one subject spread over too many lines. The engine already detects the ingredients: foreign headings and the heading-owner table in `@cli/templates/precision.go`, restatement across documents, normative wording, and body links that belong in the graph.
- Two kinds, in order of evidence: (a) **by type** — one document proposed as N drafts of different types with relations, the source edited down to what its type owns per `concepts/content-kind-ownership` rule 2; (b) **by sub-surface** — one over-cap document proposed as N same-type drafts linked `related`, with `##` headings and per-section `@path` clusters as candidate boundaries; `search-documents.spec` is its first test.
- Boundary signals a proposal can read without judgment: a section's modal density (normative → `spec` or `rule`), "we chose … because" narrative (→ `adr`), numbered imperative steps (→ `guide` or `plan`), tables and registries (→ `doc`), per-section `@path` clusters (→ separate sub-surfaces). The judgment "is this one subject" stays with the user.
- Contract boundary: proposing is content shaping and stays inside `architecture/store-not-method-engine`; the hook cannot make the one-subject judgment (`spec-contract.md`, Enforcement), so the instrument proposes, the user confirms, and every product is `draft`. The `actualize` track of `/archcore:review` already has the shape scope → verdict per finding → confirmed fixes; decomposition is one more verdict kind, with a budget named before it runs (caps rule clause 10).
- Side effect that raises its value: content moved out of `doc` into `spec`, `rule`, or `adr` becomes injectable at edit time; the same knowledge stops being search-only.

## Recommendation

**Refine.** One package, cheapest first, no cap relaxed:

1. **Engine — numbers.** Keep `MaxSpecBodyLines` at 120; add the per-type advisory constants of the Q4 table for the types with measured artifacts; defer the eight zero-document types; report, never block. Extend no code-block limit to `rule`, `guide`, `task-type`, `cpat` — the body cap covers them.
2. **Runtime — procedure.** One "Over the cap" section per content contract naming that type's sub-surface, at parity with `spec-contract.md`; the `sdd`, `describe`, and `decision` gates already load the contracts.
3. **Runtime — `decompose` verdict on `actualize`.** Triggered by an over-cap finding, a foreign-heading or restatement finding, or an explicit `review --decompose <document>`. Mode (a) by type, mode (b) by sub-surface. Output: a proposal table — section → target type and document, relation to add, what the source keeps — then, on confirmation, N `create_document` drafts, `add_relation` edges, and one `update_document` on the source; the source is never deleted, normative content is never dropped, and the report names the remainder.
4. **Injection stays as is.** `doc` is not added to the allowlist; decomposition is what makes the knowledge injectable. Measure search reach afterwards on the production corpus.
5. **Canon.** The numbers go to the engine repository's own `.archcore/` per "each repository holds its own numbers"; `global` gains only the per-type sub-surface list as an extension of `concepts/caps-decompose-over-truncate` once an engine release carries the constants.

Open: the per-project override of Q4; whether the `rfc` cap of 160 fits proposals that carry a per-tool implementation section, or whether that section belongs in a `plan` by rule.

## Next Action

`/archcore:plan` in the engine repository for the per-type constants and reports, and in the plugin repository for one capability — the `decompose` verdict on `actualize` with the two split kinds and the contract sections. Dogfood in this order: `cli/search-documents.spec` (split judgment), `plugin/plugin-architecture.spec` (Surface reproduction), production `promo-subscription-landing.doc` (by type) and its six documents with a Related section; record what each proposal missed before the RFC that would make the caps and the verdict canon.
