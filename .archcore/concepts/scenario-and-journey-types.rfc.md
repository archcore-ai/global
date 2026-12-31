---
title: "Add scenario and journey: Actor-Subject Flows and Examples on the Product Track"
status: draft
tags:
  - "concepts"
  - "document-types"
  - "vocabulary"
---

## Summary

Add two document types: `scenario` in knowledge and `journey` in vision. A `scenario` records how a user or an external actor moves through a system and the concrete examples that illustrate the clauses of one `spec`; a `journey` records the intended path of a user type before any `spec` exists. Both take the actor as the subject of every line and carry no BCP 14 modal; the rules stay in the `spec`. The change is vocabulary: two types, two templates, one line format, one body cap with its split rule, three content-kind rows, two relation conventions, one tag convention, and two advisory checks in the runtime. How scenarios are discovered, written, or executed stays with the host and the user (`architecture/store-not-method-engine`).

## Motivation

The Product track stores nothing that shows how a user moves through the system. A `prd` requirement states an outcome and forbids trigger and response; a `spec` clause obligates the component and admits the user only as trigger; a `guide` is an operator's procedure. The user-side flow exists only on the side tracks — `urd` User Journeys, `strs` Operational Scenarios — that most projects skip. Concrete examples have one home: a single Given/When/Then block of 5 lines or fewer in `spec` Conformance (`plugin/.archcore/plugin/spec-single-narrative-ears-bcp14.adr`).

The investigation in `concepts/bdd-document-type-evaluation` found the gap real and bounded. Every practice in the territory — BDD, Specification by Example, use cases, Example Mapping, Feature Mapping — separates the rule from the example and takes the actor as the subject of the example (`concepts/bdd-and-adjacent-practices`). Smart's three-layer model names the middle layer directly: "the Business Flow layer represents the user's journey through the system", sitting between business rules and technical detail in readability and in volatility. The same investigation found what the gap is not: "the canonical description of how the system works" is the `spec`'s definition, and a type carrying rules would be a second `spec`.

Two worked cases drove the request: a conversational skill with no test runner, where the behavior to record is the system's response to each user type, and a complex system where a separate interaction record is to stay in sync with its `spec`. Neither is served by the citation path — a Conformance line citing `@features/*.feature` — because the first has no feature file to cite and the second needs the flow, which no test file carries.

## Detailed Design

### Two types

| | `journey` | `scenario` |
|---|---|---|
| Category | vision | knowledge |
| Records | the intended path of one user type through the system, before a contract exists | the realized path and the examples that illustrate cited `spec` clauses |
| Subject of a line | the actor | the actor |
| Modal | none | none |
| Data in steps | none; `[assumption]` density unbounded, as in `idea` | required in Examples; optional in Flows |
| Required sections | Intent, Actors, Journeys, Open Questions | Subject, Actors, Flows, Examples, Open Questions |
| Routing test | no `spec` exists that this document illustrates | a `spec` exists that this document illustrates |
| `accepted` means | the team agreed this is the wanted interaction | a reader confirmed the examples against the running system, by a test run or by hand |
| `rejected` means | the interaction was abandoned | the examples no longer hold and no replacement was written |
| Tense test | "we want the user to be able to…" | "the user does… and sees…" |

The pair mirrors `idea` → `prd`: an exploratory vision document and the record it becomes. Smart's finding settles the name of the vision half — user stories "are transitory planning artifacts that can be disregarded at the end of an iteration" (Smart 4.1.4, 5.5.1), which is `plan` content, discharged at closeout; the durable narrative is the journey, Smart's own word for the middle layer.

### Templates

`journey`:

- **Intent** — the goal, the actor, and the outcome in one header — `In order to <goal> / As a <actor> / I want <outcome>` — followed by a short narrative. [assumption] The header duplicates `prd` Vision content when both exist; the ownership row below assigns the header to `journey` and the measured goal to `prd`.
- **Actors** — a table: user type, who they are, what they want.
- **Journeys** — one subsection per actor: numbered steps in the actor's words, no data, no UI mechanics; alternative paths as Extensions.
- **Open Questions** — the red cards: what the team does not know.

`scenario`:

- **Subject** — the system and the `spec` clauses this document illustrates, by clause number; who depends on the illustration.
- **Actors** — as in `journey`.
- **Flows** — one subsection per actor: an `Anchors:` line of `@path` references to the code and test files the flow walks; numbered steps, each an actor action followed by the observable response; Extensions for alternative and failure paths.
- **Examples** — Given/When/Then blocks, each headed by a title that names what is special about the example and by the clause it illustrates; an `Examples` table with a `notes` column where several cases share one shape; a Background block for context shared by every example.
- **Open Questions** — as in `journey`.

Template rules from Smart chapter 5 that the precision check reports: a title names an activity the actor performs; steps are declarative, `Given` in the past tense, one action per `When`, no UI mechanics; examples carry no dependency on one another.

### Line format

`concepts/document-prose-canon` gains a sixth format, F6 — actor-subject step: `<Actor> <action>; <system> <observable response>.` or `Given|When|Then|And|But <observation>.` One step carries one action or one observation, holds 20 words or fewer, and carries no modal. Assignment: `journey` — Product, profile ISO, F6 · F4, metric "every step names its actor · body ≤ 120 lines"; `scenario` — Knowledge, profile ISO, F6 · F4 · F5, metric "every flow carries an Anchors line · body ≤ 120 lines". Both are claim-recording types under `skills/_shared/precision-rules.md` rule 7.

### Body cap and decomposition

Both types carry a quality cap of 120 body lines, the number `spec` carries (`@cli/templates/precision.go`, `MaxSpecBodyLines`), counted the same way — headings and blank lines included — so one number reaches every project through the engine. The cap is a proxy for one subject per document, and the procedure of `concepts/caps-decompose-over-truncate` governs whatever the number becomes:

1. Reference, do not reproduce — an `Anchors:` line cites a flow's code and test files; utterances, payloads, and screens longer than one example row cite their fixture by `@path`.
2. Route foreign content to its owner — a rule to the `spec`, a wanted outcome to the `prd`, a delivery task to the `plan`, a stakeholder need to the `urd`.
3. Split by sub-surface. The sub-surface of both types is the **actor**: Flows and Journeys are already sectioned per user type, so a document over the cap becomes one document per actor — `<subject>-<actor>` — each carrying its own Subject or Intent, linked to its siblings with `related`, and each still `depends_on` the one `spec` it illustrates.
4. Where the actor is one and the cap is still exceeded, the second boundary is the `spec` clause set: a `scenario` illustrates one `spec`, and a `spec` split by sub-surface takes its scenarios with it, one per part.
5. IF no boundary is unambiguous, THEN the document stays whole and the excess is reported; normative content is never deleted to fit, and the write is never rejected.

A `journey` over the cap is a signal that the narrative has taken on rules or data; the remedy is step 2 before step 3.

### Content-kind ownership

Three rows join the table in `concepts/content-kind-ownership`:

| Content kind | Owner | Section |
|---|---|---|
| Intended user path before a contract exists; the goal-actor-outcome header | `journey` | Journeys; Intent |
| User-perspective flow with extensions, anchored to code | `scenario` | Flows |
| Concrete example with data illustrating a clause | `scenario` | Examples |

Rule 2 of that document applies between the pair: when a `scenario` takes over a flow, the author edits the `journey` down to intent in the same change. The restatement check compares wording; a `spec` clause and the example that illustrates it differ by construction — component subject with a modal against actor subject without one.

### Relations

- `scenario depends_on spec` — the primary edge, per Smart 5.5.1: "the primary association should be between a scenario and the feature it illustrates". It is the edge the engine's cascade notice reads (`@cli/cmd/hook_post_tool_use.go`), so a `spec` edit reaches its scenarios. One scenario document depends on one `spec`; a scenario that needs two marks a capability boundary drawn in the wrong place.
- `scenario implements journey` — the more specific document is the source (`concepts/relation-conventions`); a `journey` edit reaches its scenarios by the same notice.
- `journey related prd`, `journey related idea` — peers on vision; `scenario related scenario` between the parts of a split.
- No edge from `spec` to `scenario`. A scenario edit that changes observable behavior enters `/archcore:plan` as a `modifies` delta and receives a verdict against the covering `spec` (`skills/_shared/verdict-contract.md`); the chain "scenario → spec → code" is that route, not a reverse edge.
- `supports` stays available for a scenario whose examples were run and passed, as an evidential claim; it produces no cascade notice.

### Tags

Frontmatter tags carry what Gherkin carries as `@tags` (Smart 5.5.4, 11.4.2): `actor:<type>`, `component:<name>`, `nfr:<concern>`. A link to a `plan` task or a backlog item is a tag, never an edge.

### Category and counts

`journey` belongs to vision as intent; `scenario` belongs to knowledge as a record of how the system is used, with status carrying before-versus-after as `spec` does (`concepts/spec-boundary-contract-repositioning`). The accepted vocabulary becomes 23 types: 13 vision, 8 knowledge, 2 experience. Relation count stays 7.

### Runtime

- `sdd` track gains one conditional instrument, `illustrate`, entry `sdd.illustrate` after `sdd.design`, once per capability, producing a `scenario` with `depends_on` → the `spec` just designed, when Δ names a user-facing surface or grounding detects a BDD runner. Its exit checks: mandatory sections; every flow carries an Anchors line; every cited clause exists in the `spec`; the body is within the cap or the split procedure was applied and the remainder reported.
- The path instrument of the conductor produces a `journey` when the work changes a user path that no `spec` covers, with or without a `prd`; `sdd.require` produces only a `prd`. `sdd.illustrate` links the `scenario` to the `journey` with `implements`.
- `sdd.design` gains an advisory exit check: each Normative Behavior clause is illustrated by one example, in Conformance, in a `scenario`, or in a cited feature file.
- `closeout.verify` gains an advisory check in Smart's two report kinds: readiness — every example of each `scenario` on the branch was run or confirmed — and coverage — no `spec` clause on the branch lacks an example, no cited scenario file is unnamed by a `spec`. [assumption] Coverage per clause needs stable clause identifiers, the open item `spec-single-narrative-ears-bcp14.adr` records.
- `describe.read` reads `features/*.feature` when present as evidence for a `spec`'s Failure Behavior and Conformance, and the describe track may produce a `scenario` for existing behavior as it produces a `spec`.
- `/archcore:plan` produces a `scenario` or a `journey` when the request names the type, as its first word or as a slug in backticks; a slug elsewhere in topic text names no type. A `scenario` needs the covering `spec` and no code. `/archcore:review` writes a `scenario` for user-facing behavior that runs under a covering `spec` and has none.
- A compatibility probe on the pattern of `skills/_shared/research-compatibility.md` gates the two names on the CLI release that ships them; on an older engine the runtime files nothing and reports the required version.

### Document track

The Product track in `concepts/document-tracks` reads `(rnd) → (journey) → idea → prd → spec → (scenario) → plan`; both new steps are optional, as `(rnd)` is.

### Integration path

Executable examples stay in the test tree. The recipe "Archcore + Cucumber", authored per `product/author-an-integration-recipe`, tells the agent to cite the feature file from Conformance, to search the `spec` before editing a feature file, and to store as a `scenario` only what no runner executes. The recipe and the type split by executability; neither replaces the other.

### Known limitations, accepted with this proposal

- Archcore does not execute a `scenario`; `accepted` is the word of whoever confirmed it, as for `evidence`.
- A `scenario` gains staleness detection and edit-time injection only through its Anchors lines; a flow without anchors is the un-checked document that erodes trust (`plugin/.archcore/plugin/diagram-support-research.rnd`).
- `journey` overlaps `urd` User Journeys, and `scenario` overlaps `strs` Operational Scenarios, on tracks a project rarely runs together; the overlap is the same as `prd` Requirements against `srs`.
- No code-to-document link exists; a marker in code naming its governing `scenario` is a separate investigation.
- Whether an agent gains accuracy from example bodies in context, beyond a citation, is unmeasured.
- The 120-line cap is a line count, not a token count; the comment on `MaxSpecBodyLines` records why it stays one.

### Out of this RFC

- A `story`, `usecase`, `example`, or `sequence` type; the name `feature`; a `bdd` track or a BDD-first expert path; discovery gates; generation of documentation from tests or code; `.feature.md` files inside `.archcore/`.

## Drawbacks

- Two more types against "simplicity by constraint" (`product/design-principles`), and two more enum values in every routing prompt on every turn. Mitigated by one decidable routing test between the pair and one decidable test against `spec`: the subject of the line.
- A sixth line format for the canon and the hook, and one more body-cap constant.
- Scenarios can degrade into test scripts — Smart's named anti-pattern. Mitigated by the template rule against UI mechanics and by the 20-word step metric; not removed.
- `journey` and `scenario` can restate each other's flows. Mitigated by ownership rule 2 and the restatement check; the check compares wording and misses paraphrase by design.
- The volatility Smart assigns to the flow layer means `scenario` Flows go stale faster than `spec` clauses; the Anchors line is a mitigation, not a cure.
- A split by actor multiplies documents for a system with many user types; the alternative — one long document — is the one the cap exists to prevent.

## Alternatives

- **No type: Conformance citations and the integration recipe only.** Rejected: empty for a project with no BDD runner, and carries no flow.
- **One `bdd` type carrying rules and examples.** Rejected: the rules are `spec` content; a second owner of graded behavior is the `prd`-versus-`frd` hesitation `no-frd-type-prd-scope-rule.adr` rejected.
- **The name `feature`**, MDG-executable as `slug.feature.md`. Rejected: collides with the runtime's capability vocabulary and with "feature-scoped `prd`"; executability comes from the recipe instead.
- **The name `story`.** Rejected: names a discardable planning artifact (Smart 4.1.4) and pulls authors and models toward the "As a … I want" card.
- **One type with status carrying journey-to-scenario.** Rejected: the two differ in category, in template weight, and in the presence of data; the routing test would become a judgment about text instead of a check on the graph.
- **Widen the Conformance example allowance.** Rejected by `concepts/caps-decompose-over-truncate`: examples would displace rules in the one document that owns rules.
- **Separate `usecase` and `example` types.** Rejected: two routing decisions for one content kind; Cockburn places story, use case, and example on one precision axis.
- **No body cap for the new types.** Rejected: a type without a cap has no split signal, and the hook reports nothing; the caps rule says each cap needs a number and a procedure, not the absence of one.

## Per-tool implementation

**cli** — `@cli/templates/templates.go`: two `DocumentType` constants, two `categoryMap` entries, two `ValidTypes` entries, `generateScenarioTemplate` and `generateJourneyTemplate`, the catalog one-liners and server instructions the file carries; `@cli/templates/precision.go`: mandatory-section sets, `ProfileISO` assignment, format F6 checks (no modal, actor subject, 20-word step, Anchors line per flow), heading-owner rows for Flows, Examples, Journeys, Intent, and body-cap constants `MaxScenarioBodyLines` and `MaxJourneyBodyLines` at 120 with the same counting as `MaxSpecBodyLines`; `@cli/templates/source_extensions.go`: add `.feature` so a bare `features/login.feature` mention counts as a path reference; tests beside each. The cascade relation set is unchanged.

**plugin** — `skills/_shared/scenario-contract.md` and `skills/_shared/journey-contract.md` at parity with `spec-contract.md`, each with an "Over the cap" section naming the actor as the sub-surface; `skills/_shared/precision-rules.md` rule 7 lists both as claim-recording types and names F6; `skills/_shared/prd-contract.md` ownership table gains the three rows; `skills/_shared/tracks/sdd.md` gains `sdd.illustrate`, plus the `sdd.design` advisory check; `skills/_shared/delta-routing.md` registers the `illustrate` instrument and the path instrument that produces a `journey`; `skills/_shared/tracks/closeout.md` gains the readiness and coverage checks at `closeout.verify`; `skills/_shared/tracks/describe.md` reads feature files and may produce a `scenario`; the Named type path of `skills/_shared/delta-routing.md` produces both names on `/archcore:plan`; a compatibility file on the `research-compatibility.md` pattern gates them.

**docs** — `concepts/document-types.md`, `reference/document-format.md`, `reference/mcp-tools.md`, the command pages, the precision-checks page, changelog.

**global** — on acceptance: `concepts/core-concepts`, `concepts/document-types-reference`, `concepts/document-prose-canon`, `concepts/content-kind-ownership`, `concepts/relation-conventions`, `concepts/document-tracks`, `concepts/glossary`, and every count of types; `product/integration-recipes` catalog gains the Cucumber recipe when authored.

## Adoption

1. Review this RFC against the two worked cases: write the English-learning skill's `journey` and `scenario` as drafts in the shape above, in that repository, and record what the shape lacked.
2. Author the "Archcore + Cucumber" recipe for one repository that keeps `features/*.feature`; record what the citation path leaves without a home.
3. Accept or reject on those records; on acceptance, an `adr` extends this RFC per the decision track.
4. Engine: types, templates, checks, caps, tests — the `cli` repository's plan; release notes name the vocabulary version.
5. Runtime: contracts, gates, instruments, named-type entry, compatibility probe — the `plugin` repository's plan, after the engine release.
6. Shared context and docs site per the lists above.
