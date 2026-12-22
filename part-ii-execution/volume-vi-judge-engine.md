# Volume VI — Judge Engine

*Question answered:* How subjective quality is evaluated.

Chapter 4 named the Judge Engine as the component that executes Judges (single or
multi-Judge, with Consensus/Voting) and routes to a Human Reviewer where the Contract
requires it, tracking Judge Drift and Calibration over time (Volume I). This Volume
specifies the mechanics: what a Judge is architecturally, how one or many Judges combine
into a verdict, how a Judge produces and maintains a trustworthy Confidence value, and
when a Human Reviewer — the same entity Volume II defines, not a separate ad hoc
concept — takes over. Everything here runs only after Validation has already passed
(Validation before Evaluation, Chapter 3); the Judge Engine picks up exactly where
Volume V's Validator Pipeline hands off.

| Section | Role |
|---|---|
| Judge Architecture | What a Judge consists of; Independent Oracles applies at its strictest here |
| Single Judge | Baseline case — one Judge, one Conversation, one Confidence-qualified Result |
| Multi Judge | More than one Judge assesses the same Conversation — for independence, or for stability; not the same purpose |
| Consensus | How disagreement among Multi Judge Results gets resolved into one verdict |
| Voting | One specific Consensus mechanism — counting discrete verdicts against a threshold |
| Confidence | How a Judge produces its own Confidence value (production, not consumption — Chapter 6 covers consumption) |
| Admission | Whether a Judge's verdicts agree with human judgment well enough to use it at all, shown before use |
| Calibration | Whether a Judge's stated Confidence actually tracks its accuracy, against a reference |
| Human Review | Where the Human Reviewer Oracle gets invoked — by Contract, low Confidence, disagreement, or as calibration ground truth |
| Judge Drift | What Semantic Regression (Volume X) is to the subject, Judge Drift is to the Oracle |

## Judge Architecture

A Judge, architecturally, mirrors a Validator's three parts with one difference that
changes everything downstream: a probabilistic assessment process (typically an AI
model, given specific criteria drawn from a Quality Contract clause, Volume VII), a
target — Conversation and/or Artifacts, same as a Validator — and a binding to the
Contract clauses it assesses. Unlike a Validator, a Judge's Result MUST carry a
Confidence value (Glossary), because its check is not a pure deterministic function of
its input the way a Validator's is. This is also where Independent Oracles (Chapter 3)
applies at its strictest: a Judge assessing Semantic or Business Quality is exactly the
case that principle was written for, since a Judge drawn from the same model family as
the system under test risks failing to notice precisely the errors that family is prone
to. A Judge's architecture MUST make its criteria explicit and inspectable, for the same
reason Chapter 3 requires Contracts over Assertions: a Judge whose criteria live only
inside an opaque model prompt is no more auditable than an inline assertion buried in
test code.

## Single Judge

The baseline case, the same role Single LLM plays among architectural patterns (Chapter
7): one Judge assesses one Conversation against one Contract clause, producing one
Confidence-qualified Result. Every other section below is naturally described as
"Single Judge plus one added mechanism" — Multi Judge adds more Judges, Consensus and
Voting add a way to reconcile them, Admission adds a check before use, Calibration and
Judge Drift add tracking over time,
and Human Review adds a different kind of Oracle entirely. Single Judge alone already
satisfies everything the Glossary and Chapter 3 require of a Judge; nothing below is
required for correctness, only for the specific concerns — independence, disagreement,
drift — that scale introduces.

The one-clause-one-Result correspondence above is a requirement on what a Result may
claim, not merely a description of the common case. Where a Contract clause's criterion
spans multiple independent assertions, the Judge necessarily reduces several internal
verdicts to one score, and that reduction MUST be declared: the Result MUST state that it
is an aggregate over multiple assertions rather than present its score as an atomic
verdict on a single one (`assertions`, Appendix C §C.7). A faithfulness score of 0.92 over a dozen separable claims is
not a verdict that the response is 92% faithful; it is a mean, and one load-bearing claim
being wrong is exactly the failure it conceals. This is the same requirement
"Everything has Confidence" (Chapter 3) makes one level up — a Result must be explicit
about what it does and does not cover, rather than leaving a consumer to infer it from a
number's shape. Volume VII's Expectations section states the authoring-side preference
that follows from this: decompose the clause where the assertions differ in what their
failure costs. The same rule applies to aggregates across many Results (honest
denominators, Volume I, Chapter 6 — Aggregate Basis).

## Multi Judge

Multi Judge runs more than one Judge against the same Conversation, but the reason
matters, and the two common reasons are not interchangeable. Running genuinely different
Judges — different model families, different criteria phrasings — is what actually
delivers on Independent Oracles: it is the only version of Multi Judge that can catch a
blind spot a single Judge, however carefully prompted, structurally cannot see on its
own. Running the same Judge multiple times (repeated sampling of one model, one prompt)
instead reduces sampling noise — it makes one Judge's own verdict more stable, but does
nothing for correlated blind spots, since every sample still shares the same underlying
weaknesses. A Contract that specifies Multi Judge for independence and one that
specifies it for stability are asking for different things, and a Multi Judge
configuration MUST be explicit about which it is providing.

## Consensus

Consensus is how disagreement among a Multi Judge configuration's individual Results
gets resolved into one verdict for the Execution. Disagreement itself is informative,
not merely noise to average away: a Conversation that genuinely independent Judges
assess differently is evidence that the Conversation sits in ambiguous territory, the
same signal Chapter 6's Confidence Model already treats a single low-Confidence Result
as — and for the same reason, unresolved Consensus disagreement is a legitimate trigger
for Human Review (below), not just a mechanical tie-break. What Consensus resolves and
how differs by the reason Multi Judge was configured (above): disagreement among
independent Judges says something about the Conversation; variance among repeated
samples of the same Judge says something about that Judge's own stability instead, and
the latter is closer to a Calibration concern than a Consensus one.

A Judge that has missed a Seeded Control (Volume VIII) does not take part in Consensus
for the affected clauses in that run. A Multi Judge configuration MAY declare a quorum
(`min_qualified`, Appendix A §A.7): the minimum number of qualified Judges the panel
needs. At or above it, Consensus proceeds among the qualified Judges; below it, the
panel's Results for the affected clauses are `not_assessed`. Without a declared quorum
the full panel is required, so any exclusion falls below it. Either way, a Result
produced by a panel MUST state how many Judges were configured and how many were counted
(`panel`, Appendix C §C.7). A consensus of two out of three is a different finding from a
consensus of three, and the honest-denominator rule (Volume I, Chapter 6) applies to a
panel as it does to an aggregate. In a stability configuration, where one Judge is
sampled repeatedly, a miss excludes every sample. There, `panel` counts samples: those
configured (`samples`) and those counted.

## Voting

Voting is one specific Consensus mechanism: converting several Judges' discrete
pass/fail verdicts into one Result by counting them against a threshold. It is not the only
way to reach Consensus — an alternative is combining Judges' Confidence-qualified scores
directly, such as a Confidence-weighted average, rather than counting discrete verdicts
— but Voting is the simplest and most auditable, since a Report (Volume XI) can state a
vote count plainly without needing to explain a weighting formula. The threshold is `majority` (more than half), `unanimous` (all), or a stated fraction
greater than one half and at most one (Appendix A §A.7). It is counted against the Judges
whose verdicts were actually counted (`panel.counted`, Appendix C §C.7), not the Judges
configured, and in a stability configuration against the samples. A verdict is reached
when the pass votes, or the fail votes, number at least the threshold times that count,
rounded up: a threshold of 0.75 with five counted Judges needs four. A fraction of one
half or less is not allowed, because a tie would then satisfy both sides at once. A panel
configured for independence MUST declare its threshold: its purpose is to catch what one
Judge cannot see, and under a majority the Judges that missed a defect outvote the one that
found it, so the choice between "the majority decides" and "one finding counts" is the
author's to make, not a default's. In a stability configuration the default is `majority`.
Where
neither side reaches the threshold, including a tie, the Consensus's `on_disagreement`
policy applies; routing to Human Review is the default, consistent with Consensus's
treatment of disagreement above. An odd panel does not guarantee an odd count: excluding
a Judge after a missed Seeded Control can leave an even number.

## Confidence

Chapter 6 already specified what a Result's Confidence value is used for once it exists
— the Confidence Model that decides whether a Result counts at face value or gets
routed to Human Review. This section specifies how a Judge produces that value in the
first place. A Judge's Confidence comes from one of two sources: the underlying model's
own token-level probability on its verdict, or an explicit self-rating the Judge's criteria
instruct it to produce alongside its verdict. The degree of agreement observed across a
Multi Judge panel is not a third: it belongs to Consensus, is reported as the panel's
(`panel`, Appendix C §C.7), and MUST be treated as a distinct signal, not a substitute for a
Judge's own stated Confidence. Regardless of source, the Glossary's constraint holds:
Confidence reflects the Judge's own uncertainty in its verdict, not the underlying Quality
dimension's importance (Business Quality weighting, Chapter 2) and not how many other
Judges agreed with it (Consensus).

**The Confidence of a voting panel.** The side of the verdict is the Judges who voted for
the panel's verdict, however it was reached: by the threshold, or by
`on_disagreement: fail`. The panel Result's Confidence MUST be the lowest own Confidence
among them, so the Result is `actionable` only when every one of them reached the clause's
`confidence_threshold`. In a stability configuration, the same holds over the samples. Where
`on_disagreement` sends the disagreement to Human Review, the panel Result records no
Confidence of its own, and the Human Reviewer's Result decides. For example, under
`threshold: unanimous` with `on_disagreement: fail`, one Judge votes `fail` at 0.95 and two
vote `pass` at 0.90: the verdict is `fail`, its side is the first Judge, and the panel
Result records 0.95.

## Admission

Admission asks the question that comes before the others: whether a Judge's verdicts
agree with human judgment well enough for it to be used at all. A Judge returns a verdict
and a Confidence whatever its quality. Nothing in its output shows whether the verdict
tracked reality, and a Judge that reports a defect in everything, with total conviction,
looks diligent until its verdicts are compared with someone else's. Admission makes that
comparison before the Judge's Results are relied on, against a **Reference Set**: items
whose correct verdict Human Reviewers have established, which the Judge then assesses.

A Judge configuration is **admitted** when the most recent record of its agreement with a Reference Set
shows that the agreement meets a threshold the Project set (Appendix C §C.3, Admission).
The record MUST state the Reference Set and its version, how many items were scored and
how their correct verdicts were distributed, the raw agreement, and an agreement measure
corrected for chance, by name and value. Raw agreement alone misleads: where most items
carry one verdict, a Judge that always gives it agrees with most of them and has shown
nothing. Which measure to use and what threshold is enough are a Project's decisions, as
the size of an Aggregate Basis is (Volume I, Chapter 6); this specification requires only
that they are stated. The record is never modified, and a Judge that does not reach the
threshold is recorded as not admitted, which withdraws any earlier admission of that
configuration.

Admission belongs to one Judge configuration, as "the same Oracle" is decided on a
Result's `oracle` (Appendix C §C.7): a changed model, prompt, or criteria is a different
Judge and needs its own admission. A Multi Judge panel is admitted when every Judge
configuration in it is. A Project MAY require admission before a Judge's Results count:
a Quality Gate that declares `require_admitted_judges` (Appendix A §A.10) treats a Result
from a Judge configuration that is not admitted as blocking, and records why
(`judge_not_admitted`, Appendix A §A.12). Whether or not any Gate requires it, every
Report shows the Judges in its scope that have not been admitted (Volume XI).

A Reference Set is evidence about a Judge, and the rules that keep Seeded Controls
honest apply to it (Volume VIII):

- its verdicts SHOULD be established by Human Reviewers independent of whoever tunes the
  Judge, and SHOULD NOT be updated from how the Judge performs on it;
- items used to align the reviewers with each other SHOULD be left out of the score;
- each reviewer SHOULD label each item without seeing the others' labels, and every
  disagreement SHOULD be settled by an arbitration whose reasoning is recorded and
  referenced from the record of admission;
- it SHOULD draw items from more than one source, so that a Judge is not admitted on one
  kind of input alone;
- it SHOULD be versioned like a Dataset (Volume IV); an item seen by someone who tunes the
  Judge is exposed, and SHOULD NOT be used to admit that Judge again.

The rule that an Oracle's input carries no answer key (Volume VIII, Seeded Controls) applies
to a Reference Set in full: a Judge being admitted never receives an item's label.

Admission, Calibration, and Seeded Controls answer different questions. Admission asks,
before use, whether a Judge's verdicts agree with human judgment. Calibration (below)
asks, over time, whether its Confidence tracks its accuracy. Seeded Controls ask, in each
run, whether it can still see a class of defect, and whether it reports one that is not
there. A Judge that is not admitted is not one to gate on; a Project MAY still use it to
sort Results for a Human Reviewer, who then decides (Volume VII).

## Calibration

Calibration checks whether a Judge's stated Confidence values actually track its real
accuracy over time — whether a Judge that reports 90% Confidence is right about 90% of
the time it says so, evaluated against a reference. Unlike Consensus, which resolves
disagreement at assessment time for one Conversation, Calibration operates across many
historical Results, comparing a Judge's own verdicts and Confidence values against
ground truth — ordinarily Human Reviewer Results designated for exactly this purpose
(Volume II — Human Reviewer "MAY be designated as the reference against which a Judge's
Confidence and Judge Drift are measured"). A Judge whose stated Confidence turns out not
to track its accuracy is miscalibrated regardless of how often it is individually
correct — miscalibration is an error in the second axis Chapter 6 named (verdict and
Confidence are separate), not a correctness problem in the first.

Calibration looks back: it can show that a Judge has become unreliable only after
enough reviewed history has accumulated to reveal it, and every Result produced in the
meantime is counted. It cannot catch a Judge that went blind today, whether through a
changed prompt, a model version that resolves differently behind the same identifier,
or a configuration error. That is the job of Seeded Controls (Volume VIII), run in the
same Execution batch: a defect control, with a planted, known defect the Judge must
detect, and a clean control, free of it, that the Judge must pass, before its other
Results in that run are treated as `actionable`. The two mechanisms answer different
questions. Calibration asks whether a Judge's Confidence tracks its accuracy over time. A
Seeded Control asks whether the Judge can see this class of defect at all, right now,
and only where it is there. Neither replaces Admission (above), which compares a Judge's
verdicts with human judgment before it is used.

## Human Review

Human Review is the process that invokes the Human Reviewer Oracle (Volume II) — this
Volume does not define a separate concept. Six distinct triggers converge on the same
Oracle: an Expectation MAY bind directly to a Human Reviewer instead of a Judge, for
Scenarios where policy requires human sign-off regardless of what any Judge would
conclude (Volume VII); a Contract MAY require Human Review routinely for a given
Scenario (safety-critical or high-stakes Business Quality cases, Chapter 2); Chapter 6's
Confidence Model routes a Judge Result below its Contract's Confidence threshold to
Human Review before it is allowed to affect an aggregate; unresolved Consensus
disagreement among independent Judges is itself grounds for Human Review, above; and a
Human Reviewer's Results serve as the reference Admission, Calibration, and Judge Drift
(above and below) measure against. The sixth is narrower: a Human Reviewer settles a Seeded Control — confirming that its
planted defect actually reached the Evidence where the control declares
`confirmed_by: human_reviewer`, or confirming a control that no independent reference
Oracle catches before it is used to gate an Oracle (Volume VIII). A Human Reviewer's own Result MAY carry a Confidence value (Volume II),
assessed the same way a Judge's is, but a Human Reviewer is never itself subject to
Admission, Calibration, or Judge Drift tracking — those measure a Judge against a Human Reviewer as
ground truth, not the reverse. Where Human Review is triggered by a Judge's low
Confidence or by unresolved Consensus, the Human Reviewer's Result resolves the Result
that triggered it (Volume I, Chapter 6 — Result Resolution): the Judge's or panel's
Result stays in the record, and the Human Reviewer's becomes the one the Aggregation
Model reads.

A Result awaiting a Human Reviewer's response carries the disposition `awaiting_review`
(Appendix C §C.7). No judgment has been made yet, so `verdict` is `null` and
`confidence` is `"not_applicable"`: markers that no judgment exists, never a default
verdict or a zero score. This MUST NOT persist indefinitely: an
Expectation bound to Human Review SHOULD specify a `review_timeout` (Appendix A §A.5),
after which the Contract's `on_timeout` policy applies: `block` leaves the Result
blocking; `escalate` passes the review to the Role named in `escalate_to`, and the Result
stays `awaiting_review` until a reviewer holding that Role returns a verdict. Neither
policy ever produces a verdict by itself. The default, absent an explicit
policy, is to treat the Result as blocking — an unanswered review is never silently
treated as a pass, the same posture Chapter 3's Deterministic Infrastructure and
Independent Oracles principles already take toward anything unresolved or unverifiable.

A Judge (or Human Reviewer interface) that cannot be reached at all — a network timeout,
a provider rate limit, a crash in the Judge Engine, occurring after Validation has
already passed — produces a Result with disposition `oracle_unavailable` rather than a
low-Confidence verdict; no verdict was reached, so `verdict` is `null`. This is the
Evaluation-stage counterpart to the infrastructure-level Retry Volume III scopes to the
Execution stage, and the same prohibition carries over without exception: an
Oracle that could not be reached MUST NOT be silently retried until a favorable verdict
appears, and an Execution MUST NOT proceed as if Evaluation had passed simply because
the Oracle never answered. Once the Oracle can be reached again, it MAY assess the stored
Evidence as a new, recorded Result that resolves the `oracle_unavailable` one (Volume I,
Chapter 6 — Result Resolution). No verdict existed, so this is not a retry toward a
favorable one; whatever the new Result says stands.

A call to an Oracle that fails in transport before any verdict comes back (a dropped
connection, a timeout, a rate-limit response) MAY be re-attempted within the same
assessment, within the Execution's `timeout` (Appendix A §A.9). Every attempt is recorded
in the Result's `supporting_evidence`. This is not the retry prohibited above: no verdict
has been seen, so there is nothing to retry away from. Once any response carrying a
verdict arrives, it stands, whatever it says. If every attempt fails, the Result is
`oracle_unavailable`.

## Judge Drift

Judge Drift is to a Judge what Semantic Regression (Volume X) is to the system under
test: a change in behavior, detected against a reference point over time — just applied
one level up, to the Oracle rather than the subject it assesses. Where Calibration asks
whether a Judge's Confidence values are accurate right now, Judge Drift asks whether the
Judge's verdicts or Confidence behavior have changed from what they used to be — whether
yesterday's Judge would still agree with today's Judge on the same evidence. A cluster
of low-Confidence Results concentrated on one Judge, already named in Chapter 6 as a
signal worth surfacing independently of any individual Result, is frequently the first
visible symptom of Judge Drift rather than noise; a sustained divergence from Human
Reviewer agreement over time is a stronger, slower-forming one. Judge Drift is a
Reporting-level concern (Volume XI) in the same way Semantic Regression is: it is
detected by comparison across many Results over time, not read off any single Execution.

---

Together with Volume V, this Volume completes both concrete Oracles the Glossary names —
Validator and Judge — and, through Human Review, brings in the third. Every Result the
Decision Pipeline (Chapter 6) aggregates, regardless of which Oracle produced it, now has
a fully specified origin: deterministic and unconfident by construction (Volume V), or
probabilistic and Confidence-qualified by construction (this Volume), or human and
possibly either (Human Review, above). Part II — Execution is complete once this Volume
is confirmed: Volumes III through VI together specify how a Scenario becomes a Result,
from triggering an Execution to producing the evidence Chapter 6 turns into a decision.
