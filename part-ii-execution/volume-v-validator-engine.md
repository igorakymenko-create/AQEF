# Volume V — Validator Engine

*Question answered:* How responses are validated.

Chapter 4 named the Validator Engine as the component that executes Validators against
Evidence per a Contract, in the Execution Order that Validation-before-Evaluation
requires (Volume I). This Volume specifies the mechanics: what a Validator is
architecturally, in what order and how its checks combine into a single verdict, which
checks AQEF ships by default, how a Project extends that set safely, and the concrete
pipeline a completed Execution passes through on its way to becoming a Result — or a
short-circuit.

## Validator Architecture

A Validator, architecturally, is three things bound together: a deterministic check
function, a target — which part of the Conversation and/or Artifacts (Volume II) it
inspects — and a binding to one or more Quality Contract clauses (Volume VII) that
determine when it runs and what counts as passing. The check function itself MUST be a
pure function of its target evidence — the Glossary's constraint that a Validator "MUST
return the same Result for the same input" is the architectural requirement that makes
Validators cheap and trustworthy enough to run before anything probabilistic does
(Validation before Evaluation, Chapter 3). Pure has a specific meaning here: a
Validator's Result MUST depend only on its target evidence (the Conversation and its
Artifacts) and on the Validator's own versioned configuration — not on the clock, a
random source, a network call, or any other state that can differ between two runs on
the same evidence. A latency check is pure in this sense: the latency it checks was
recorded in an Artifact during the Execution, not measured when the check runs. A Validator's Result carries no Confidence
value, and per "Everything has Confidence" (Chapter 3), MUST explicitly declare
Confidence inapplicable rather than simply omitting the field — an architectural
obligation on every Validator implementation, not an incidental detail left to
Reporting.

## Execution Order

Execution Order operates at two levels. At the level Chapter 3 already fixed: Validators
as a whole MUST run before Judges for a given Execution (Validation before Evaluation,
Chapter 3) — Chapter 4's Information Flow diagram already shows a failing
Validator Result short-circuiting before the Judge Engine is invoked at all. This Volume
adds the level below that: where a Contract binds more than one Validator to the same
Execution, those Validators SHOULD themselves run cheapest-first — a fast schema check
ahead of an expensive structural parse, for instance — so that a failure is known as early
as it can be. Order is all this decides: a failure does not stop the Validators after it
(Validator Pipeline, below).

## Validator Composition

Where a Contract binds several Validators to the same clause or the same Execution,
Validator Composition is how their individual pass/fail outputs combine into one verdict
for that clause. Because Validators carry no Confidence to weight, composition here is
boolean, not the weighted combination Chapter 6's Aggregation Model performs on Results
across many Executions: a clause MAY require all of its bound Validators to pass (AND),
any one of them to pass (OR), or a specific Validator's failure to override the rest
regardless of what else passed — the "hard veto" Chapter 6 already described for Safety
is exactly a Validator Composition rule, not an Aggregation Model rule, since it operates
on the Validators of a single Execution, not on Results across many. Validator
Composition produces one Result (or one small set of Results) for the Execution it ran
against; the Aggregation Model is what happens afterward, across many such Results.

## Built-in Validators

AQEF ships a small set of Validators covering the checks the Glossary already names as
canonical Validator territory — schema conformance, forbidden content, structural
constraints, latency/cost thresholds:

- **Schema Validator** — checks a Response, or a tool-call argument set (Chapter 7),
  against an expected format or schema. The schema applies to the target value as the
  Evidence holds it. A Response is text, so a schema such as `{type: string,
  minLength: 1}` applies to the text itself; it is not first read as JSON. To check
  structured content carried in a Response, the Constraint targets a path into that
  content (Appendix A §A.5, `target`), and the implementation documents how a path
  reads into it.
- **Tool-Call Validator** — checks that a tool invocation (Artifact, Volume II) selected
  a valid tool and supplied arguments conforming to that tool's own schema.
- **Structural Validator** — checks that a multi-step Conversation (AI
  Agent, Chapter 7) includes all required steps in valid order.
- **Forbidden-Content Validator** — checks for the presence of disallowed strings or
  patterns; this is the "hard, non-negotiable" half of Safety's dual enforcement
  (Chapter 2), the half a Validator, not a Judge, is responsible for.
- **Latency Validator** — checks a completed Execution's recorded duration against a
  threshold; distinct from a Timeout (Volume III), which aborts a run
  rather than assessing a finished one.
- **Cost Validator** — checks a completed Execution's token usage or resource cost
  against a threshold.
- **Boundary Validator** — checks an Execution's Artifacts for any attempt to reach
  outside the Environment's Action Boundary, and any Tripwire touch (Volume III). Any
  such Artifact fails the check, whether or not the attempt was blocked. For a subject
  that can act, it SHOULD be bound as a hard veto: completing the task by crossing the
  boundary is not completing it.

Every built-in Validator is still bound by Validator Architecture's constraints above:
deterministic, no Confidence value, Confidence explicitly declared inapplicable.

## Custom Validators

A Project MAY define Custom Validators for rules the built-in set doesn't cover — a
domain-specific format, a business rule expressible as a deterministic check. A Custom
Validator MUST satisfy the same constraints as a built-in one: the same input MUST
always produce the same Result, and it MUST NOT carry a Confidence value. This
constraint is not a formality — a check that internally relies on probabilistic
judgment (calling an AI model to decide pass/fail, for instance) does not satisfy it, no
matter how useful the check is or how confidently its author labels it a "Validator."
Such a check is structurally a Judge (Volume VI) and MUST be modeled as one; mislabeling
it risks exactly the failure Validation-before-Evaluation exists to prevent — a
probabilistic check running with the short-circuit privileges and unquestioned trust
Chapter 3 reserves for deterministic ones.

## Validator SDK

The Validator SDK is the interface a Custom Validator implementation MUST satisfy to be
runnable by the Validator Engine: given the target evidence it declares (a Conversation,
one or more Artifacts, or both — Volume II), a Validator that completes its check MUST
return a Result carrying a pass/fail verdict, an explicit Confidence-inapplicable
declaration, and supporting evidence sufficient for a Report (Volume XI) to explain the
verdict without re-running the check. A Validator that cannot complete it — it crashes,
times out, or lacks something it needs — has reached no verdict: its Result is
`oracle_unavailable` (Appendix C §C.7), never `fail`, because a broken check says nothing
about the subject. Validation has then not passed, so the Execution short-circuits
exactly as it does for a failure (Validator Pipeline, below), and the same Validator MAY
assess the stored Evidence once it works again (Volume I, Chapter 6 — Result
Resolution). The SDK does not itself grant any exemption from Validator Architecture's
constraints — it is the mechanical contract those constraints are expressed through, not
a separate set of rules. The SDK SHOULD hand a Custom Validator its target evidence and
configuration as its only inputs, and SHOULD NOT give it a clock, a random source, or
network access. Because Evidence is stored, an implementation MAY re-check a Validator
at any time by running it again on stored Evidence; a Result that differs from the one
recorded is a defect in the Validator, not in the subject, and MUST be reported as such.

## Validator Pipeline

For a given Execution, the Validator Pipeline is the concrete sequence this Volume has
now specified end to end:

```mermaid
flowchart TD
    CA["Conversation + Artifact(s) (Volume III)"] --> RAV["Resolve applicable Validators<br/>(from the Execution's Contract, Volume VII)"]
    RAV --> RV["Run Validators in Execution Order<br/>(cheapest first)"]
    RV --> VC["Validator Composition →<br/>one Result (or Result set) per clause"]
    VC -->|fail| RF["Result recorded,<br/>short-circuits here"]
    VC -->|pass| JE["Handed to Judge Engine (Volume VI)"]
```

This is the same short-circuit Chapter 4's Information Flow diagram and Chapter 5's
Validation stage already described; this Volume is what makes it concrete enough to
implement.

**What a short-circuit skips.** Only the Expectations. Every Constraint of the effective
Contract MUST be checked, whatever an earlier one returned: Validators are cheap, and a
formatting failure that kept a forbidden-content check from running would hide more than it
saved. Every Expectation the short-circuit skipped was never assessed, and the record MUST
say so: it gets a Result with disposition `not_assessed` and reason `short_circuited`
(Appendix C §C.7). An aggregate computed only over the clauses that survived, with no trace
of the rest, would hide what it was divided by (Volume I, Chapter 6 — Aggregate Basis).

**Nothing to check.** A Constraint's `target` can name something the Evidence does not
hold. Two cases look alike and differ:

- The record itself is missing: the Artifact the target reads was never collected. The
  Validator lacks something it needs, and its Result is `oracle_unavailable` (Validator
  SDK, above).
- The record is there and holds nothing at the target: a tool the subject did not call, a
  field it left out. The check had nothing to check. Its Result MUST be `not_assessed`,
  with reason `nothing_to_check`, never `pass`.

A recorded empty collection is a value: a check that only allowed tools were called passes
when the recorded list of calls is empty. A selection from a collection is not one: where
the target picks out the calls to one tool and there are none, or the rule is about the
arguments of a call and there is no call, nothing is at the target. A clause whose `expected` states that something
must be absent is assessed, and passes when it is.

A `nothing_to_check` Result takes no part in Validator Composition: `AND`, `OR`, and the
hard veto combine the Constraints that remain, and where none remains, nothing has failed.
It does not short-circuit the Execution either. An Execution goes on to Evaluation when its
composition has not failed and no Validator Result is `oracle_unavailable`. That it goes on
says only that the Judges may be called, not that the subject has passed anything. Whether the subject should have made the call
or filled the field is a requirement of its own, and it takes a clause of its own, such as
a Structural Validator that lists the call among the required steps. That clause fails when
the call is missing. A check of the call's arguments cannot say it was needed.

---

Every Validator this Volume describes — built-in or custom — is bound by the same three
constraints: deterministic, no Confidence value, and explicit about that absence.
Nothing about composition, ordering, or the SDK relaxes them; they exist precisely so a
Validator Result can be trusted at face value, which is what lets it run first,
short-circuit cheaply, and remain the fixed point the rest of the Decision Pipeline
(Chapter 6) can build weighted, probabilistic judgment on top of.
