---
title: "Evaluate a BDD Scenario Document Type Against the Accepted Vocabulary"
status: draft
tags:
  - "concepts"
  - "document-types"
  - "vocabulary"
---

## Goal

Decide whether Archcore adds a document type for Gherkin-style behavior scenarios stored in `.archcore/`, which category it takes, and where its boundary against `spec` and `prd` lies. The request framed the artifact as "the canonical description of how the system works". The verdict feeds `concepts/scenario-and-journey-types`.

## Questions

1. Which content kind would the type own that no accepted type owns today?
2. Does a stored scenario keep the value BDD promises when Archcore does not execute it?
3. Vision or knowledge?
4. Which document objects — scenario, story, use case, sequence — does the territory justify, and at what cost?
5. Which alternative covers the need without a type — citation, track, integration recipe, living-documentation mechanics — and how does a scenario stay in sync with its `spec`?

## Approach

Desk research on 2026-09-15, no spike. Read the shared context, the engine's type registry, precision code, and post-write cascade hook (`@cli/templates/templates.go`, `@cli/templates/precision.go`, `@cli/cmd/hook_post_tool_use.go`), the runtime's contracts and tracks, and the plugin repository's prior type decisions (`spec-single-narrative-ears-bcp14.adr`, `no-frd-type-prd-scope-rule.adr`, `diagram-support-research.rnd`). External sources, including *BDD in Action* read directly, are registered in the linked `research`. Two worked cases were supplied by the requester: an English-learning skill with no test runner, and a complex system whose user interaction is to stay in sync with its `spec`.

## Findings

### Q1 — the homeless content is the user-perspective flow and its examples, not "how the system works"

- "How the system works" is `spec`'s definition (`concepts/document-types-reference`); a second knowledge type claiming it reproduces the `prd`-versus-`frd` hesitation `no-frd-type-prd-scope-rule.adr` rejected.
- The Product track holds no user-side flow: `prd` Requirements state outcomes and forbid trigger and response; `spec` obligates the component; `guide` is an operator's procedure. Flows exist only in `urd` User Journeys and `strs` Operational Scenarios — `@cli/templates/templates.go:1415`, `@cli/templates/templates.go:1673` — on tracks most projects skip.
- `spec` admits one Given/When/Then block of 5 lines or fewer in Conformance (`@cli/templates/templates.go:1170`); examples beyond it have no home.
- The disambiguator is the subject of the line: component with a modal → `spec`; actor without one → scenario. `WHEN the user requests a refund within 14 days, the service MUST approve it` against `Given Anna bought a book on 1 Sep, When she requests a refund on 10 Sep, Then she sees the refund approved`. Gherkin's `Rule:` over `Example:` encodes the same split.
- The English-learning skill: rules (wrong answer, level advance, scoring) are `spec` clauses; user types (beginner, advanced, returning) are one flow each plus examples with real utterances — the content the Product track drops today. No runner exists, so only a stored document serves it.

### Q2 — a stored, unexecuted scenario loses BDD's execution value; the flow loses nothing

- Every primary source ties the value to execution (Cucumber, North, Adzic — linked `research`). Archcore executes nothing (`architecture/store-not-method-engine`); MDG needs `.feature.md`, and the write guard blocks editor writes into `.archcore/`, so an in-store file is prose.
- A copy of `features/*.feature` under `.archcore/` is a second canon (`skills/_shared/precision-rules.md` preamble; `product/integration-recipes` clause 15).
- The flow granularity is not executed by any tool in the territory — Smart's Business Flow layer is read, not run — so the execution argument weighs on examples only.
- No stored scenario artifact exists in any ecosystem repository; the skill above is the first candidate.

### Q3 — knowledge, with status carrying before-versus-after

- Before code a scenario is an acceptance criterion (Spec Kit, Kiro); after code it is verified behavior. Archcore resolved the duality for `spec` — bidirectional, knowledge, `draft` until closeout verifies (`concepts/spec-boundary-contract-repositioning`) — and a vision placement would add a fourth completion-signal owner (`concepts/content-kind-ownership` clause 5).
- The narrative before any `spec` exists is a different document: vision, exploratory, no data — the pair of `scenario` as `idea` is the pair of `prd`.

### Q4 — two candidates survive, one per category

| Candidate | Verdict |
|---|---|
| `scenario` — actor-subject flow + examples, knowledge | adopted by the requester on 2026-09-15 |
| `journey` — actor-subject narrative before a `spec`, vision | survives; routing test: a `spec` to illustrate exists → `scenario`, none → `journey` |
| `story` | rejected as a name — Smart 4.1.4, 5.5.1: stories are "transitory planning artifacts", the class `plan` holds and `closeout.discharge` removes; the name pulls authors toward the "As a … I want" card |
| `feature` | rejected — collides with the runtime's capability vocabulary and "feature-scoped `prd`"; MDG executability comes from the recipe instead |
| `bdd` | rejected — names a method; no accepted type is named after a practice |
| `usecase` + `example` separately | rejected — two routing decisions for one kind; Cockburn puts story, use case, example on one precision axis |
| `sequence` | rejected — Mermaid inside `spec` or `adr` per `diagram-support-research.rnd`; a user-subject sequence is the journey or the flow |

- Cost: engine constants, templates, precision checks and a sixth line format; runtime contracts, one instrument, checks, a compatibility probe; seven shared-context documents and the docs site — the path `research` took (`product/research-direction`). Recurring: two more enum values in every routing prompt (`no-frd-type-prd-scope-rule.adr`). Under the requester's premise that an argued extension is open, a cost, not a veto; `product/design-principles` "fixed set of types" is read as "extension through an RFC", as the three prior additions were.
- UX: a scenario is the one artifact a product owner, a tester, and a developer all already write; the routing question is one BDD authors already answer. For the agent the subject test is decidable from the line, unlike `spec`-versus-`doc`. [assumption] Neither measured.

### Q5 — alternatives and the sync chain

- **Citation path** exists: Conformance cites `@features/*.feature` (`cli/.archcore/document-types/writing-spec-documents.guide`); explicit `@path` references match regardless of extension (`@cli/internal/mcp/tools/search_documents.go`), so `path_ref` and `PreToolUse` injection work today. It carries no flow and is empty without a runner.
- **Track**: none needed. Seven of eight rungs of Smart's pyramid have an owner and a gate in `sdd`; the missing rung is one conditional instrument after `sdd.design`, on the pattern of `runbook`. Discovery sessions are method and stay outside (`architecture/store-not-method-engine`). "bdd → sdd" holds: Formulation output already enters `sdd.require` and `sdd.design`; the runtime's *capability* is Smart's *feature*, Smart's *capability* is the umbrella `prd`.
- **Integration recipe** exists as a mechanism (`product/integration-recipes`, trigger "two artifacts of one purpose under two paths"). "Archcore + Cucumber" covers the `.feature` family (Cucumber, Behave, pytest-bdd, Reqnroll, godog, Playwright-BDD); Gauge, Concordion, Robot need one each. It is the executable half; the type is the readable half; they split by executability.
- **Living documentation**: Archcore has co-location, `@path` drift advisory, and edit-time injection; it lacks execution (by design) and code-to-document links (separate investigation). A scenario earns the three properties only through `Anchors:` lines — Smart ranks the flow layer as the volatile one. Public wording stays "checked for drift", never "generated from tests".
- **Sync chain**, verified in the engine: the cascade notice reads incoming `implements`, `depends_on`, `extends` edges only (`@cli/cmd/hook_post_tool_use.go:77`); `supports` is silent. `scenario depends_on spec` carries spec-to-scenario; scenario-to-spec-to-code is the `modifies` route with a verdict (`skills/_shared/verdict-contract.md`), not a reverse edge. Observed 2026-09-15: writing the linked `research` flagged this document as `depends_on`.

### What the flow takes from BDD

| Element | Where it lands |
|---|---|
| Rules separated from examples | `spec` = rules; `scenario` Examples; advisory check on `sdd.design` |
| Actor-subject flow and narrative | `scenario` Flows (knowledge), `journey` (vision) |
| Scenario ↔ feature as the primary association, stories by tag (Smart 5.5.1) | `scenario depends_on spec`; plan and backlog links as tags |
| Scenario form (Smart chapter 5): activity title, declarative steps, Background, example tables, no dependencies | the `scenario` template and line format F6 |
| Cross-cutting tags | `actor:`, `component:`, `nfr:` |
| Feature readiness and coverage (Smart 11.2); ATDD two-way rule | advisory checks at `closeout.verify` / `review --drift`; needs stable clause IDs |
| Feature files as evidence for existing behavior | `describe.read` reads `features/*.feature` |
| Examples as an elicitation device | question template at `sdd.design`: "one example where this rule does not apply" |
| Uniform "In order to / As a / I want" header | `journey` Intent |
| Not taken | execution, generation, discovery sessions, directory hierarchy, `story` type |

## Recommendation

**Refine.** Not the requested type — "how the system works" is `spec`'s — but the pair it uncovered: `scenario` (knowledge) and `journey` (vision), with the subject of the line as the boundary against `spec`, `scenario depends_on spec` as the sync edge, the `modifies` route as the reverse direction, and `Anchors:` lines as the price of staying alive. Cheapest first: the Cucumber recipe, the two advisory checks, then the type pair through `concepts/scenario-and-journey-types`.

## Next Action

The `rfc` is drafted at `concepts/scenario-and-journey-types`. Write the English-learning skill's `journey` and `scenario` as drafts in that repository, author the "Archcore + Cucumber" recipe for one repository with `features/*.feature`, and record what either shape lacked; those records decide the RFC through `/archcore:document` at `decision.resolve`.
