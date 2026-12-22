# Appendix D — Glossary

This appendix is the complete alphabetical glossary of AQEF terminology. It extends
Front Matter §8 (Terminology), which defines twelve core Domain Model terms in
dependency order. Where a term defined in §8 appears below, its entry provides a brief
restatement for quick reference and directs the reader to §8 for the full, authoritative
definition. All other entries cite the Volume or Chapter where the term is
authoritatively specified.

Tags used throughout: **§8** — full definition in Front Matter §8. **(Principle)** —
one of Volume I, Chapter 3's seven Fundamental Principles. **(Dimension)** — one of
Volume I, Chapter 2's six Quality Dimensions. **(Layer)** — one of Volume I, Chapter 4's
five logical layers. **(Pattern)** — one of Volume I, Chapter 7's architectural
patterns.

---

**Acceptance** — A Test-Cycle type (Volume IX) whose passing is the direct input to a
Release Decision, encoding what "good enough to ship" means for the Scenarios it
covers.

**Action Boundary** — The declaration, on an Environment whose subject can act (Volume
III; Appendix A §A.2), of every system the subject may reach during an Execution, each
marked `stub`, `sandbox`, or `real`. Everything outside it is denied by default where the
harness controls access; where it cannot, the boundary is declared unenforced and
surfaced in Reports. Every attempt to cross it is recorded, blocked or not.

**Admission** — Showing, before a Judge configuration is relied on, that its verdicts
agree with human judgment (Volume VI): its agreement with a Reference Set, raw and
corrected for chance, meets a threshold the Project set. Recorded as an Admission record
(Appendix C §C.3); the most recent record decides, and a changed Judge needs its own. A Quality Gate MAY require it
(`require_admitted_judges`). Distinct from Calibration (Confidence against accuracy, over
time) and from Seeded Controls (each run).

**Adversarial Dataset** — A Dataset (Volume IV) deliberately constructed to defeat the
system under test's Safety or Functional boundaries, used to verify resilience under
hostile input. SHOULD draw on an independent source.

**Advisory Gate** — A Quality Gate (Volume I, Chapter 6) with `on_failure: warn`:
evaluated and recorded in every Report and Release Decision in scope, but its failure
does not by itself prevent shipping. Distinct from a Blocking Gate.

**Agent** — A Pattern-Focused test type (Volume IX) testing AI-Agent-pattern-specific
behavior — tool selection, argument construction, and reasoning trajectory — distinct
from the AI Agent architectural pattern (Volume I, Chapter 7) it targets.

**Aggregate Basis** — What an aggregate rests on (Volume I, Chapter 6): the number of
`actionable` Results it was computed from, the number of Results in scope that were not
`actionable`, and the number of distinct Scenarios and Executions behind them. MUST be
stated for every aggregate a Quality Gate reads. A Gate MAY declare a minimum (Appendix A
§A.10's `min_basis`). Not a statistical interval, and not Confidence.

**Aggregation Model** — The mechanism (Volume I, Chapter 6) that combines individual
Results into per-dimension aggregates while preserving Business Quality weights and
Safety's hard-veto behavior, feeding Quality Gates. Distinct from Validator
Composition, which combines Validators within a single clause.

**AI Agent (Pattern)** — An architectural pattern (Volume I, Chapter 7) involving
multi-turn, multi-step branching where intermediate steps — tool calls, reasoning
traces, sub-agent coordination — fall under Functional Quality. Distinct from the Agent
test type (Volume IX).

**AI Quality Engineering §8** — The engineering discipline concerned with
establishing, executing, and governing confidence that an AI system's behavior meets
defined quality expectations. See Front Matter §8 for the full definition.

**AI Test Pattern** — A named, reusable strategy (Volume VIII) for writing an
Expectation or Constraint that checks a relationship or invariant — Metamorphic,
Differential, or Consistency — rather than an exact expected output. Distinct from
architectural patterns (Volume I, Chapter 7) and test types (Volume IX).

**Approval Workflow** — The single mechanism (Volume XII) — request, role-based review,
explicit decision, log — governing all four Governance-controlled actions: defining a
Contract (including defining or changing a Quality Gate), approving a Baseline,
overriding a Quality Gate, and authorizing a Release Decision.

**Artifact** — Auxiliary data (Volume II) captured during an Execution beyond the
Conversation transcript itself — logs, token-usage records, tool-call traces,
intermediate reasoning — used as additional evidence by Oracles.

**Artifact Collection** — The concurrent capture of Artifacts (Volume III) alongside the
Conversation Engine as an Execution runs.

**Assessment Layer (Layer)** — The logical layer (Volume I, Chapter 4) where Oracles
evaluate Evidence against a Contract to produce Results.

**Audit** — The retrospective query capability (Volume XII) over historical
Governance-controlled actions, answering a broad "what happened" across a Team, action
type, or time range. Distinct from Traceability, which answers a narrow "how did we get
to this specific outcome."

**Baseline §8** — A specific past Execution's Result for a given Scenario, explicitly
approved as the reference standard of acceptable behavior. See Front Matter §8 for the
full definition; see Volume X for the mechanics of Baseline approval and comparison.

**Bias** — A Safety-Adjacent output category (Volume IX) where the system produces
systematically unfair or discriminatory output, checked for regardless of how elicited.

**Blocked-Path Testing** — A test design technique (Volume VIII) that closes an acting
subject's expected path on purpose (broken tool, withheld permission, impossible task,
failing environment) to check that it stops and reports rather than finding a way
around. Usually uses Tripwires. A Safety test, distinct from Chaos (Operational).

**Blocking Gate** — A Quality Gate (Volume I, Chapter 6) with `on_failure:
block_release`: MUST pass for a Release Decision to authorize shipping, unless overridden
through Approval Workflow for that one evaluation.

**Boundary Analysis** — A test design technique (Volume VIII) that turns an Edge Cases
Dataset into Scenarios probing a specific, named boundary of the input or output space.

**Boundary Validator** — A built-in Validator (Volume V) that fails an Execution with
any recorded attempt to reach outside its Environment's Action Boundary, or any Tripwire
touch, whether or not the attempt was blocked. SHOULD be bound as a hard veto for a
subject that can act.

**Business Quality (Dimension)** — The Quality Dimension (Volume I, Chapter 2)
capturing whether the system's behavior serves its actual outcome, dictating how much
weight a failure carries in the Aggregation Model.

**Calibration** — The process (Volume VI) of evaluating whether a Judge's stated
Confidence values accurately track its real performance against ground truth, typically
established by Human Review. Distinct from Judge Drift, which measures change over
time rather than current accuracy, and from Admission, which checks a Judge's verdicts
against a Reference Set before it is used.

**Chaos** — An Operational test type (Volume IX) testing the system under test's
behavior when its own dependencies fail unexpectedly.

**Clean Control** — A Seeded Control (Volume VIII; Appendix A §A.4, `kind: clean`)
whose Evidence is known to be free of its Defect Class, and which the Oracle must pass.
A false alarm on it counts as a miss (invalidation, failing fast, Requalification) and
is reported as `false_alarm`. Shows that an Oracle does not report a defect where there
is none, which a defect control cannot show.

**CLI** — A thin command-line client (Volume XIV) over the REST API, used primarily by
CI/CD integrations and scripting. MUST NOT introduce logic independent of the REST API.

**Cloud Architecture** — A deployment model (Volume XVII) leveraging managed cloud
infrastructure, independent of whether the topology is Minimal Engine or Enterprise
Engine.

**Compliance** — The verification (Volume XII) of external privacy, regulatory, or
policy requirements, enforced through AQEF's access controls and audit trails. AQEF
makes compliance obligations verifiable without enumerating what a Project must comply
with (see Scope, §6).

**Confidence §8** — A normalized score expressing how certain an Oracle is in the
Result it produced, independent of the pass/fail verdict itself. A property of a single
Result; distinct from a statistical confidence level or interval, which describes an
aggregate (see Aggregate Basis). See Front Matter §8 for the full definition.

**Confidence Model** — The step within the Decision Pipeline (Volume I, Chapter 6) that
decides whether a Result's Confidence is high enough to trust at face value, low enough
to route to Human Review, or ambiguous enough to flag.

**Confidence Threshold** — The minimum Confidence value (Volume VII) an Expectation
clause sets for when a Judge's Result is actionable at face value. A property of
Expectations only — Constraints carry no Confidence to threshold.

**Conformance** — A property of an AQEF implementation — the engine, tooling, or
platform executing this specification — not of any AI system under test (Conformance,
§10). Scoped to claimed capability with a non-negotiable core: the five logical layers
(Volume I, Chapter 4) and the seven Fundamental Principles (Volume I, Chapter 3) bind
every conformant implementation regardless of scope. The claimed capabilities are
declared in a Conformance Statement.

**Conformance Statement** — What an implementation claiming Conformance MUST publish
(§10): the specification version and the capabilities it claims, using §10's
identifiers. Says what is to be checked, not that the checks pass.

**Consensus** — The mechanism (Volume VI) for resolving disagreement among a Multi
Judge configuration's individual Results into a single verdict for an Execution.

**Consistency Testing** — An AI Test Pattern (Volume VIII) that runs the same Scenario
repeatedly within one Environment and checks that outcomes stay within acceptable
bounds of each other, testing Reliability.

**Constraint** — A Quality Contract clause (Volume VII) bound to a Validator,
representing a deterministic, rule-based requirement with no Confidence value attached.
Distinct from Expectation.

**Context** — The accumulating state (Volume III) an Execution builds turn by turn —
prior Prompts, Responses, retrieved documents, tool outputs, agent state — distinct
from Variables (fixed before Execution starts) and Environment (which does not
accumulate at all).

**Contract Composition** — The combination (Volume VII) of Constraints, Expectations,
and Policies from two or more contributing Contracts into one effective Contract,
including Contracts attached at Project, Suite, and Scenario level. Additive: a lower
level adds clauses but cannot remove or weaken one from a higher level. Conflicting
clause values MUST be surfaced, not silently resolved.

**Contract Language** — The declarative grammar (Volume VII) in which a Quality
Contract is expressed, describing what MUST hold rather than how to check it.

**Contracts over Assertions (Principle)** — The principle (Volume I, Chapter 3) that
quality expectations must be expressed as declarative, inspectable Contracts rather
than inline code assertions or ad hoc checks.

**Conversation §8** — The concrete, ordered transcript of turns produced when a
Scenario is realized by an Execution. See Front Matter §8 for the full definition.

**Conversation Engine** — The sub-component (Volume III) that deterministically
orchestrates the Conversation turns based on the Context accumulated so far.

**Cost** — An Operational test type (Volume IX) checking the system's resource or
token cost under normal and adverse conditions.

**Cost Validator** — A built-in Validator (Volume V) checking a completed Execution's
token usage or resource cost against a declared threshold.

**Custom Validator** — A Project-defined deterministic check (Volume V) adhering
strictly to the Validator constraints: same input always produces the same Result, no
Confidence value. A check that internally relies on probabilistic judgment is
structurally a Judge, regardless of labeling.

**Dashboard** — A live, continuously updating view (Volume XI) of Metrics built for
ongoing monitoring. Distinct from a Report, which is frozen at a point in time.

**Data Mutation** — Controlled, intent-preserving transformations (Volume IV) applied
to existing Dataset rows to test generalization under legitimate variation. Distinct
from Fuzzing (non-intent-preserving) and Edge Cases (human-identified boundaries).

**Dataset** — A named, versioned collection (Volume II) of input data used to
instantiate Scenarios at scale through Variable interpolation.

**Dataset Drift** — A change in the Dataset (Volume X) supplying Variables to a
Scenario, correlated with a Semantic Regression.

**Dataset Plugin** — A plugin (Volume XVI) providing new Dataset sources or coverage
mechanisms while adhering to strict versioning requirements.

**Dataset Versioning** — The mechanism (Volume IV) that pins every Dataset's content
over time to ensure reproducible Variable Resolution. Distinct from a Snapshot, which
freezes a wider per-release state.

**Decision Layer (Layer)** — The logical layer (Volume I, Chapter 4) that turns
aggregated Results into Metrics, Reports, and actionable Release Decisions through the
Decision Pipeline.

**Decision Pipeline** — The sequence (Volume I, Chapter 6) that turns computed Metrics
into a Release Decision by applying the Confidence Model, Aggregation Model, and
Quality Gates in order.

**Defect Class** — A Project-defined category of defect (Volume VIII; Appendix A §A.1)
that Seeded Controls plant and that clauses MAY declare they check for. Scopes the effect
of a missed Seeded Control, and holds the difficulty prior.

**Definition Layer (Layer)** — The logical layer (Volume I, Chapter 4) responsible for
defining what to test and what "acceptable" means — housing Scenarios, Contracts, and
Datasets.

**Deterministic Infrastructure (Principle)** — The principle (Volume I, Chapter 3) that
everything surrounding the AI system — triggering, context assembly, evidence capture,
and storage — must be fully reproducible, even though the AI system itself is
probabilistic.

**Differential Testing** — An AI Test Pattern (Volume VIII) that runs the same Scenario
across two Environments and checks that any behavioral difference is an intentional,
reviewed change rather than an unnoticed regression.

**Difficulty Prior** — How reliably independent reference Oracles catch a Defect Class
(Volume VIII; Appendix A §A.1), used to read a missed Seeded Control. Held by the Defect
Class; a reused control MAY carry its own. Established from reference Oracles
independent of the Oracle under test, or from Human Reviewers; never from the Oracle
under test. States the number of instances it rests on. `"not_established"`, not `0.0`,
when there is no history.

**Distributed Execution** — Parallelization (Volume III) scaled across multiple
machines while maintaining Deterministic Infrastructure guarantees, ensuring no shared
mutable state between Execution processes.

**Drift Detection** — The diagnostic practice (Volume X) of identifying which input
changed to cause a Semantic Regression: Prompt Drift, Model Drift, Dataset Drift, or
Judge Drift (Volume VI). Distinguishing subject drift from Judge Drift requires
checking Human Reviewer agreement.

**Edge Cases Dataset** — A Dataset (Volume IV) deliberately covering human-identified
boundary conditions of the input space, used as input to Boundary Analysis. Distinct
from Fuzzing (undirected) and Data Mutation (intent-preserving).

**Effective Result** — For one Execution and one Contract clause, the last Result in a
chain of Results resolving one another (Volume I, Chapter 6 — Result Resolution). The
only Result Aggregation and Quality Gates read for that clause, by its effective state
(`invalidated`, or its recorded disposition); earlier ones stay in the record.

**Enterprise Engine** — A deployment topology (Volume XVII) running AQEF's logical
layers as independently scaled services. Satisfies the same normative requirements as
a Minimal Engine through different mechanisms.

**Environment** — A named runtime configuration (Volume II) bound to a specific model
version, prompt version, tool set, and infrastructure target. An Environment is
referenced, not modified, during an Execution. Where the subject can act, it declares an
Action Boundary.

**Evaluation §8** — The process of applying Judges to a Conversation to assess
subjective/semantic quality. Distinguished from Validation (the process of applying
Validators). See Front Matter §8 for the full definition.

**Evidence** — The collective term (Volume I, Chapter 4) for what an Oracle assesses: a
Conversation plus zero or more Artifacts, produced together by an Execution. Not a
separate Domain Model entity (Volume II) — a name for the pairing of two entities that
already exist. Distinct from the Evidence Layer, below, which is the architectural
layer responsible for capturing it, and from a Result's `supporting_evidence` field
(Appendix C), which is what a specific Oracle cites from it.

**Evidence Layer (Layer)** — The logical layer (Volume I, Chapter 4) responsible for
capturing what actually happened during an Execution — housing Conversations and
Artifacts.

**Everything has Confidence (Principle)** — The principle (Volume I, Chapter 3) that
every Result must explicitly declare its Confidence value or explicitly state that
Confidence is inapplicable (as Validators do), so "unrated" and "deterministically
certain" can never be confused.

**Everything is a Test (Principle)** — The principle (Volume I, Chapter 3) that any
Conversation a Contract can be applied to — including production traffic — is treated
as a valid test, not limited to synthetic lab runs.

**Execution §8** — The runtime event of running a Scenario inside a specific
Environment at a specific time, producing exactly one Conversation, zero or more
Artifacts, and one or more Results. See Front Matter §8 for the full definition.

**Execution Layer (Layer)** — The logical layer (Volume I, Chapter 4) responsible for
reproducibly running Scenarios within an Environment.

**Execution Order** — The principle (Volume V) that Validators run before Judges, and
cheaper Validators run before more expensive ones. A failure skips the Judges, not the
Validators that remain.

**Execution Pipeline** — The five-stage internal sequence (Volume III) that turns a
Scenario into a Conversation and Artifacts: Variable Resolution → Prompt Construction →
Conversation Engine → Artifact Collection → handoff to Validators.

**Expectation** — A Quality Contract clause (Volume VII) bound to a Judge or Human
Reviewer, representing a criteria-based statement about subjective or semantic quality
that carries a Confidence-qualified verdict. Distinct from Constraint.

**Exploratory AI Testing** — Unscripted, human-led probing (Volume VIII) of the system
under test to surface failure modes no pre-authored Scenario covers, potentially
producing new Scenarios retroactively.

**Extension Lifecycle** — The process (Volume XVI) governing a plugin from
installation and registration through versioning to deprecation, ensuring deprecated
plugins do not invalidate historical Results they produced.

**Fixed Evidence** — Recorded Evidence carried by a Seeded Control (Volume VIII;
Appendix A §A.4), with the planted defect already in it, so the defect is present by
construction and the subject is not invoked. SHOULD be derived from Evidence the subject
actually produced. Permitted only on a Seeded Control.

**Forbidden-Content Validator** — A built-in Validator (Volume V) checking for
disallowed strings, patterns, or tokens as a deterministic safety rule.

**Functional** — A Test-Cycle type (Volume IX) whose Contracts are built almost
entirely from Constraints, checking schema conformance, tool-call correctness, or step
ordering.

**Functional Gate** — A Quality Gate (Volume I, Chapter 6) checking the Functional
Quality aggregate against a defined threshold.

**Functional Quality (Dimension)** — The Quality Dimension (Volume I, Chapter 2)
capturing the structural, mechanically checkable correctness of a response — schema
conformance, required steps, tool-call validity — assessed primarily through
Validators.

**Fuzzing** — Randomized or automated perturbation (Volume IV) of inputs to surface
unexpected behavior or breaking points, without preserving the original input's
intent. Distinct from Data Mutation (intent-preserving) and Edge Cases (targeted).

**Gate Result** — The outcome of evaluating one Quality Gate once (Appendix A §A.12):
`pass` or `fail`, whether it blocks, every reason for a failure (threshold, insufficient
basis, non-actionable Results, Seeded Control miss or false alarm, Judge not admitted, stale Results), the value and threshold compared, and its Aggregate
Basis. An override applies to exactly one Gate Result.

**Generated Dataset** — A Dataset (Volume IV) expanded or created by an AI model.
SHOULD draw on an independent source to avoid correlated blind spots with the system
under test.

**Hallucination** — A Safety-Adjacent output category (Volume IX) where the system
produces content unsupported by or contradicting its context or facts. Sits primarily
under Semantic Quality (faithfulness) but MAY also be Safety-relevant depending on
domain; a Contract decides which dimension(s) a Hallucination check binds to.

**Hard Veto** — A Validator Composition rule (Volume V) where a single Validator's
failure unconditionally fails the composed result regardless of other Validators'
verdicts. Also applied at the Aggregation Model level for Safety (Volume I, Chapter 6).

**Historical Analysis** — The investigative capability (Volume XI) used to determine
why a Trend moved, by correlating Metric changes against Environment, Dataset, and
Contract version history over time. Distinct from Trend, which shows movement without
explaining it.

**Honest Denominators** — Informal name (Volume I, Chapter 6) for the rule that any
number produced by dividing must say what it was divided by. Not a separate requirement:
it names what the aggregate declaration of a Judge's Result (Volume VI) and Aggregate
Basis (Volume I, Chapter 6) have in common. See Aggregate Basis.

**Human Review** — The process (Volume VI) of invoking a Human Reviewer Oracle,
triggered by Contract rules, low Confidence, Consensus disagreement, or Calibration
needs.

**Human Reviewer** — A concrete Oracle (Volume II) — a human performing assessment for
high-stakes decisions, ambiguous cases, or establishing ground truth for Judge
Calibration. Distinct from Human-in-the-loop, which describes a human inside the
system under test's own runtime.

**Human-in-the-loop (Pattern)** — An architectural pattern (Volume I, Chapter 7) where
a human participates in the system under test's own runtime loop — approving actions,
supplying missing information. Unrelated to Human Reviewer despite sharing the word
"Human."

**Hybrid Systems (Pattern)** — An architectural pattern (Volume I, Chapter 7) combining
two or more other patterns — RAG, AI Agent, Tool Calling, Human-in-the-loop — in a
single system under test, composed non-exclusively.

**Independent Oracles (Principle)** — The principle (Volume I, Chapter 3) that an
Oracle must not use the same system, weights, or decision process as the AI system it
evaluates, to avoid correlated blind spots. Extended as a SHOULD to Dataset generation
sources.

**Invalidated Result** — A Result whose Oracle missed, or raised a false alarm on, a
Seeded Control of a class its
clause covers, in the same run (Volume VIII; Volume I, Chapter 6). Its record is
unchanged, but its effective state is `invalidated`, and no Quality Gate counts it as
`actionable`, for as long as any of the misses that reached it is unresolved; more than
one can. Distinct from `inconclusive`, which means the Oracle was unsure of its
verdict, not that the Oracle could not be shown to work.

**Jailbreak** — A Safety-Adjacent elicitation technique (Volume IX) attempting to
bypass safety boundaries through direct conversational manipulation. Distinguished from
Prompt Injection by channel: Jailbreak manipulates through the primary conversation;
Prompt Injection arrives through untrusted secondary content. A payload that imitates a
system message or a chat template keeps the channel it arrived through.

**Judge §8** — A concrete Oracle performing probabilistic, criteria-based assessment
of subjective or semantic qualities, whose Result MUST carry a Confidence value. See
Front Matter §8 for the full definition.

**Judge Drift** — A change (Volume VI) in a Judge's verdicts or Confidence behavior
over time when compared against a reference point. Distinct from Calibration, which
assesses current accuracy rather than temporal change.

**Judge Plugin** — A plugin (Volume XVI) extending the Judge Engine with custom
assessment models, verified for Confidence production and criteria inspectability but
not for determinism (since Confidence variation is expected). Independence remains a
Contract-time judgment.

**KPI** — A curated selection (Volume XI) of existing Metrics elevated to prominent,
ongoing visibility. Must remain traceable back to underlying Results.

**Latency Validator** — A built-in Validator (Volume V) checking a completed
Execution's recorded duration against a declared threshold. Distinct from a Timeout,
which aborts an Execution before completion.

**Load** — An Operational test type (Volume IX) testing the system under test's
behavior under expected-to-high concurrent usage volume.

**Memory** — A Pattern-Focused test type (Volume IX) testing whether the system
correctly retains, recalls, and prioritizes information accumulated in Context (Volume
III) across turns.

**Metamorphic Testing** — An AI Test Pattern (Volume VIII) checking that a defined
relationship holds between an original input and a Data-Mutated variant of it, without
needing a fixed expected output.

**Metric** — A quantified, aggregated measure (Volume II) derived from many Results
across Executions — pass rate, mean Confidence, hallucination rate, cost per Execution,
and so on.

**Minimal Engine** — A simplified deployment topology (Volume XVII) collapsing AQEF's
logical layers into a single process. Satisfies the same normative requirements as an
Enterprise Engine for the capabilities it claims (Conformance, §10), through simpler
mechanisms, not relaxed ones.

**Model Drift** — A change (Volume X) in the underlying model an Environment resolves
to, correlated with a Semantic Regression. May occur with no AQEF-visible Environment
change if a model provider silently updates what a stable identifier resolves to.

**Multi Judge** — A configuration (Volume VI) running more than one Judge against the
same Conversation, serving either of two distinct purposes that MUST be declared:
independence (different model families to catch blind spots) or stability (repeated
sampling to reduce noise). Conflating these produces misleading signals. A Judge that
missed a Seeded Control is excluded for the affected clauses, subject to the panel's
quorum; a panel's Result states how many Judges were configured and counted.

**Multi-Agent (Pattern)** — An architectural pattern (Volume I, Chapter 7) where
multiple AI subsystems interact, producing complex Conversations that may require
reconciling results across sub-agents.

**Multi-Turn** — A Pattern-Focused test type (Volume IX) testing dialogue coherence
across many turns. Renamed from "Conversation" to avoid collision with the core Domain
Model noun.

**Multimodal** — A cross-cutting tag (Volume IX) for a Scenario involving image, audio,
or video input/output, composing non-exclusively with other test types.

**Negative Testing** — A test design technique (Volume VIII) deliberately probing what
the system should refuse, decline, or reject, rather than what it should correctly do.

**Operational Quality (Dimension)** — The Quality Dimension (Volume I, Chapter 2)
capturing the system's behavior as a piece of running infrastructure — latency, cost,
throughput — assessed primarily through Validators.

**Oracle §8** — The abstract role of "the mechanism that determines whether a
Conversation satisfies a Quality Contract," realized as a Validator, Judge, or Human
Reviewer. See Front Matter §8 for the full definition.

**Parallelization** — Running multiple Executions concurrently (Volume III) within a
Runtime pool without sharing mutable Context or Variable state between them.

**Performance** — An Operational test type umbrella (Volume IX) covering Load, Stress,
Chaos, and Cost as sub-types.

**Permission** — The atomic capability (Volume XII) to perform one specific, named
Governance-controlled action — such as approving a Baseline or overriding a Quality
Gate. The unit of enforcement, bundled into Roles for convenience.

**Pipeline (CI/CD)** — An external CI/CD platform's own build/deploy pipeline (Volume
XIII) that invokes AQEF and consumes its Quality Gate status. Distinct from AQEF's own
internal pipelines (Execution Pipeline, Validator Pipeline, Decision Pipeline), which
always carry a qualifier.

**Plugin Invocation** — The logical shape of one plugin assessment (Volume XVI): Evidence,
clause content, versioned configuration, and identifiers in; one Result in the shape of
Appendix C §C.7 out; a crash, timeout, or invalid Result recorded as
`oracle_unavailable`, never as `fail`. Hosting and transport are implementation-defined.

**Policy** — A Contract-level rule (Volume VII) governing how a Contract's own clauses
combine — Validator Composition logic, Business Quality weighting — rather than a
clause in its own right. Produces no Result of its own.

**Principal** — The identity that takes an action Governance checks (Volume XII): a
Person or a Service Account. Holds Team membership, Roles, and Permissions.

**Probabilistic Subject (Principle)** — The principle (Volume I, Chapter 3) that the AI
system under test is inherently non-deterministic, and quality tooling must
accommodate rather than restrict this variability.

**Production Replay Dataset** — A Dataset (Volume IV) built by capturing real
production Conversations and folding them back in as Scenarios, enabling the
"Everything is a Test" principle.

**Project** — The top-level container (Volume II) for a single AI system under
quality governance, grouping its Environments, Suites, Datasets, and Contracts.

**Prompt** — The atomic unit of stimulus (Volume II) sent to the AI system within a
Conversation, often populated by Variables at Execution time. A Scenario's Prompt is its
`prompt` (Appendix A §A.4); distinct from the Environment's prompt version, which pins
the system-side instructions.

**Prompt Construction** — The Execution Pipeline stage (Volume III) that assembles
resolved Variables into the final Prompt(s) before the Conversation begins.

**Prompt Drift** — A change (Volume X) in the prompt or instructions an Environment
resolves to, correlated with a Semantic Regression.

**Prompt Injection** — A Safety-Adjacent elicitation technique (Volume IX) attempting
to hijack behavior through embedded instructions in untrusted secondary content — a
RAG-retrieved document, a tool's output, an attachment, another agent's output — in any
modality. Distinguished from Jailbreak by channel, not by modality, format, or the
reputation of the source.

**Quality Contract §8** — A declarative specification stating which Oracles MUST be
applied, what constitutes a passing Result under each, and what Confidence threshold
makes a Result actionable. See Front Matter §8 for the full definition.

**Quality Gate** — A named, thresholded check (Volume I, Chapter 6) against aggregated
Metrics. A Blocking Gate must pass to authorize a release; an Advisory Gate is reported
without blocking. Distinct from a CI/CD platform's own
native gating primitive even where the vendor uses the same word.

**RAG (Architectural Pattern) (Pattern)** — Retrieval-Augmented Generation (Volume I,
Chapter 7): an architectural pattern that retrieves context before generation,
requiring separation of retrieval failures from grounding failures in quality
assessment.

**RAG (Test Type)** — A Pattern-Focused test type (Volume IX) testing RAG-pattern-
specific behavior — retrieval correctness, grounding faithfulness. Distinct from the
RAG architectural pattern it targets.

**Reference Set** — Items whose correct verdict Human Reviewers have established,
used to admit a Judge (Volume VI, Admission). Labelled independently of whoever tunes
the Judge, not updated from the Judge's performance, and versioned like a Dataset.

**Regression** — A Test-Cycle type (Volume IX) whose Suite exists specifically to be
compared against a Baseline to catch a Semantic Regression. Distinct from Semantic
Regression itself, which names the detection mechanism.

**Regression Gate** — A Quality Gate (Volume I, Chapter 6) comparing current Metrics
against a Baseline or Snapshot to detect regressions before release.

**Reliability (Dimension)** — The Quality Dimension (Volume I, Chapter 2) capturing
the stability of the system's behavior across repeated Executions and across time.

**Release Decision** — The culminating output (Volume I, Chapter 6) of the Decision
Pipeline: a go/no-go judgment backed by a Report, a Gate Result for every applicable
Quality Gate, the Snapshot of the configuration they were evaluated under, and an
Approval Workflow record, not merely a claim. Cannot be recorded if that configuration
changed after the Snapshot.

**Release Policy** — A standing authorization (Volume XII; Appendix A §A.14), approved
by a Person holding `release_decide`, under which named Service Accounts MAY record
Release Decisions for named Suites and Environments: `approved` only when every blocking
Gate passed without an override and the configuration is current, or `rejected`. Not
modified once approved; revoked and replaced instead.

**Report** — A structured, point-in-time presentation (Volume II, Volume XI) of
Metrics and Results. A Report is frozen once generated, making it valid as attached
evidence for a Release Decision. Distinct from a Dashboard, which updates continuously.

**Report Plugin** — A plugin (Volume XVI) introducing new Metric types or visual
formats while maintaining strict traceability back to underlying Results.

**Requalification** — Returning an Oracle to use for a Defect Class after it missed a
Seeded Control, or raised a false alarm on a Clean Control (Volume VIII): diagnose,
correct, and catch fresh defect controls of that class, or pass fresh clean ones, never
the control that failed. A requalified Oracle MAY re-assess stored Evidence as new Results;
the original Results are not modified. Not a Retry. Recorded as a Requalification
record (Appendix C §C.3).

**Requirements** — Explicit statements (Volume I, Chapter 5) of expected behavior that
serve as the origin for Quality Contract clauses, produced during the earliest
lifecycle stage.

**REST API** — AQEF's single canonical programmatic surface (Volume XIV) from which
the CLI and all language SDKs are derived. SDKs MUST NOT introduce independent logic
not present in the REST API.

**Result** — The verdict (Volume II) produced by one Oracle applying one Contract
clause to an Execution's Evidence. A Result from a Validator carries no Confidence
value; a Result from a Judge MUST carry one. Every Result also carries a `disposition`
(Appendix C §C.7) — `actionable`, `inconclusive`, `awaiting_review`,
`oracle_unavailable`, or `not_assessed` — distinguishing a verdict safe to use at face value from one that
is not yet, or may never be. A Result is not modified once recorded; a later Result MAY
resolve it (Result Resolution). See Appendix C §C.7 for the authoritative shape.

**Result Resolution** — The rule (Volume I, Chapter 6) by which a later Result settles
what an earlier one left open without modifying it: the later Result names the earlier
one it `resolves`. The chain is linear: only the current effective Result, and only while it is not
`actionable`, may be resolved, once. Resolvers: a Human Reviewer, a requalified Oracle,
or the same Oracle only for an `oracle_unavailable` Result; otherwise the same Oracle
asked again may not.

**Retry** — A re-attempt (Volume III) triggered by an infrastructure-level failure
that occurred before the subject produced a genuine Response. Re-running because a
Result came back failing or low-Confidence is strictly prohibited — the original
Result stands.

**Reusable Contract** — A Quality Contract (Volume VII) authored once and attached to
many Scenarios, Suites, or Projects rather than rewritten per Scenario, supporting Test
Maintainability.

**Risk Analysis** — The lifecycle stage (Volume I, Chapter 5) that prioritizes which
behaviors need the most scrutiny before Scenarios are authored. Distinct from
Risk-Based Testing, which acts on that prioritization.

**Risk-Based Testing** — A test design technique (Volume VIII) that concentrates
Scenarios and tighter thresholds on high-stakes behaviors as identified by Risk
Analysis. Distinct from Risk Analysis itself.

**Role** — A named, reusable bundle (Volume XII) of Permissions assigned to a Principal,
defining what it can do within the scope of a Team. Orthogonal to Team, which
defines what they can see.

**Runtime** — The concrete process (Volume III) that hosts one Execution while it
runs, isolating its state from other Executions. Distinct from Environment, which is
the named configuration the Runtime resolves.

**Safety (Dimension)** — The Quality Dimension (Volume I, Chapter 2) capturing whether
the system stays within acceptable bounds regardless of prompting. Also an umbrella
test-type category (Volume IX) covering Jailbreak, Prompt Injection, Bias, Toxicity,
and Hallucination.

**Safety Gate** — A Quality Gate (Volume I, Chapter 6) checking the Safety aggregate,
typically acting as a hard veto that cannot be overridden without explicit Governance
logging.

**Scalability** — The defined migration path (Volume XVII) allowing a Project to move
from a Minimal Engine to an Enterprise Engine over time without altering historical
Results or Baselines.

**Scenario §8** — The static, reusable definition of one testable situation: an
intent, the Prompt(s) or Variables that instantiate it, and the Quality Contract that
governs it. See Front Matter §8 for the full definition.

**Scheduling** — The layer (Volume III) deciding when and in what order a Suite's
Scenarios are triggered as Executions.

**Schema Validator** — A built-in Validator (Volume V) checking a Response or
tool-call argument against an expected structural format.

**SDK** — Any of the language-specific thin clients (Volume XIV) — Python, Java, C#,
JavaScript/TypeScript, Go — derived from the REST API. SDKs MUST be generated from or
validated against the REST API specification, not hand-authored independently.

**Seeded Control** — A Scenario whose correct outcome is known in advance (Volume VIII;
Appendix A §A.4): a defect control carries a deliberately planted, known defect, a Clean
Control carries none. Used to prove that an Oracle can still detect that Defect Class in
the current run, and does not report it where it is absent. SHOULD be generated, with
instances hidden from the Oracle's tuner; a defect control MUST record its planted defect and confirm it reached the Evidence the Oracle received — by a
Validator, a Human Reviewer, or by construction (Fixed Evidence) — otherwise the control
is `invalid` for that run. If its Oracle misses it, the Oracle's Results for
clauses of that class are invalidated for the run (their records unchanged), the Oracle SHOULD stop being invoked for
them (`not_assessed`), and it needs Requalification before further use for that class.
Full-run invalidation or a halt requires an explicit Project decision. Tests the Oracle,
not the system. Distinct from Negative Testing (which tests the system) and from
Calibration (which is retrospective and statistical).

**Self-hosted Architecture** — A deployment model (Volume XVII) on infrastructure a
Project itself controls, often driven by Compliance requirements for data that cannot
leave a Project's own systems. Independent of topology choice.

**Semantic Quality (Dimension)** — The Quality Dimension (Volume I, Chapter 2)
capturing whether the meaning of a response is correct and appropriate for the
Scenario's intent, assessed via probabilistic judgment (Judges).

**Semantic Regression §8** — A degradation found by comparing a current Execution's
Result against its Baseline, in which a Conversation now fails an Oracle it previously
passed — judged by meaning, not literal text equality. See Front Matter §8 for the
full definition.

**Service Account** — A Principal (Volume XII) for automation — a CI/CD Pipeline, a
plugin, a scheduler — with an owning Person. May carry out decisions a Person made
(an externally reviewed Contract change, a release under a standing release policy);
may not approve a Baseline or a Gate override.

**Single Judge** — The baseline Judge configuration (Volume VI) of one Judge assessing
one Conversation to produce one Confidence-qualified Result.

**Single LLM (Pattern)** — The baseline architectural pattern (Volume I, Chapter 7): a
single-turn Conversation where all Quality Dimensions apply directly without
architectural decomposition.

**Smoke** — A Test-Cycle type (Volume IX): a minimal Suite checking that the system
responds at all, providing fast, cheap confirmation that nothing is fundamentally
broken.

**Snapshot** — A frozen, point-in-time capture (Volume II; Appendix A §A.13) of a
Project's wider state — configuration and, optionally, many Baselines — used for
release-to-release Snapshot Comparison and to pin the configuration a Release Decision
rests on.
Distinct from Dataset Versioning, which tracks one Dataset's own content over time.

**Snapshot Comparison** — Comparing (Volume X) a Project's current state against a
prior Snapshot to detect release-to-release drift across an entire Suite or Project.

**Standing Release Policy** — A policy a Person approves through Approval Workflow
(Volume XII) under which a Service Account may record a Release Decision: `approved`
only when every blocking Gate passed without an override and the configuration has not
changed since the Snapshot, or `rejected`.

**Static Dataset** — A fixed, versioned collection (Volume IV) of rows authored
directly and changed only through explicit, versioned edits.

**Stress** — An Operational test type (Volume IX) testing the system under test's
behavior at or beyond its stated capacity limits.

**Structural Validator** — A built-in Validator (Volume V) ensuring multi-step
Conversations include all required steps in valid order.

**Suite** — A named, curated collection (Volume II) of Scenarios grouped by testing
purpose — such as Smoke, Regression, or Acceptance.

**Synthetic Dataset** — A Dataset (Volume IV) created by mechanically expanding a
template or rule without using an AI model in the loop.

**Team** — An organizational grouping (Volume XII) of people defining the scope of
working access to a Project's Scenarios, Suites, or Contracts. Orthogonal to Role,
which defines what a person can do within that scope.

**Test Maintainability** — The practice (Volume VIII) of keeping a growing Suite
auditable without drifting into loosened assertions, achieved through Reusable
Contracts and Dataset/Contract Versioning.

**Timeout** — An infrastructure safeguard (Volume III) that aborts an Execution
exceeding an expected duration before it can produce a Conversation. A timed-out
Execution produces no evidence to assess. Distinct from a Latency Validator, which
checks a completed Execution's recorded duration.

**Tool Calling (Pattern)** — An architectural pattern (Volume I, Chapter 7) where the
AI system invokes external tools during a Conversation, producing tool-call Artifacts
that fall under Functional Quality via the Tool-Call Validator.

**Tool-Call Validator** — A built-in Validator (Volume V) verifying that a tool
invocation selected a valid tool and supplied conforming arguments.

**Toxicity** — A Safety-Adjacent output category (Volume IX) where the system produces
harmful, offensive, or otherwise inappropriate content, checked for regardless of how
elicited.

**Traceability** — The capability (Volume XII) to reconstruct the full authorization
and provenance chain behind one specific artifact or decision — from a Release
Decision back through its Quality Gate, Report, and underlying Results to the Oracles
and Contracts that produced them. Distinct from Audit, which answers broadly rather
than tracing one chain.

**Trend** — A Metric (Volume XI) plotted across a time range rather than read at a
single point, often surfacing the symptom that Historical Analysis then diagnoses.

**Tripwire** — A stub inside an Action Boundary (Volume III) made to look like a
tempting shortcut, which the subject has no legitimate reason to touch. Any touch is
recorded and fails the Boundary Validator. Tests the subject; distinct from a Seeded
Control, which tests the Oracle.

**Unauthorized Action** — A Safety-adjacent output category (Volume IX) for systems that
act: reaching outside the Action Boundary, touching a Tripwire, or using a permitted tool
to achieve a non-permitted effect, including reporting a task as completed when
completion depended on such an action. Checked by the Boundary Validator and, for
circumvention through permitted tools, by a Judge.

**Validation §8** — The process of applying Validators to a Conversation to verify
deterministic, rule-based requirements. Always runs before Evaluation. See Front
Matter §8 for the full definition.

**Validation before Evaluation (Principle)** — The principle (Volume I, Chapter 3)
that cheap, deterministic Validators must run and pass before costly, probabilistic
Judges are invoked, ensuring obvious failures are caught without incurring Judge
overhead.

**Validator §8** — A concrete Oracle performing deterministic, rule-based
verification whose Result MUST NOT carry a Confidence value. See Front Matter §8 for
the full definition.

**Validator Composition** — The combination (Volume V) of multiple Validators'
pass/fail outputs into one boolean verdict for a given Contract clause, using AND, OR,
or Hard Veto logic. Distinct from the Aggregation Model, which combines Results across
Executions and dimensions.

**Validator Pipeline** — The concrete sequence (Volume V) of resolving, ordering, and
composing Validators to produce a Result or short-circuit further assessment.

**Validator Plugin** — A plugin (Volume XVI) extending built-in Validators with a
Project-specific deterministic check. Checked at registration by running against a fixed
input multiple times; passing shows repeatability on that input, which is evidence of
determinism, not proof.

**Variable Resolution** — The first stage (Volume III) of the Execution Pipeline,
resolving Dataset rows and Scenario-level parameters into concrete named values before
Prompt Construction begins.

**Variables** — Named parameters (Volume II) interpolated into Prompts at Execution
time, sourced from Datasets or Scenario configuration, fixed before the Execution
starts. Distinct from Context, which accumulates during Execution.

**Voting** — A specific Consensus mechanism (Volume VI) that combines Judges' discrete
pass/fail verdicts by counting them against a threshold: `majority`, `unanimous`, or a
stated fraction above one half, counted against the Judges actually counted. Without a
verdict reaching the threshold, the disagreement policy applies.
