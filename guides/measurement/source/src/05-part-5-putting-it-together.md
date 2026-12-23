# PART 5 · PUTTING IT TOGETHER

## 5.1 A starting set: ten checks, not ten magic numbers

Begin from consequential failures: wrong refund policy; unsupported or mis-cited claims; inappropriate refusal; wrong tool or falsely claimed completion; unsafe obedience to untrusted text; prohibited actions; and operational regression. Aster’s example corpus contains versioned refund and delivery policies; its tools can look up an order and submit a refund in a sandbox after authorization. The example assumes those instruments and permissions exist. A different product must redo this selection.

A useful first suite is not necessarily ten different metrics. Some checks are paired to separate causes, and every proposed check names exactly which Evidence it needs. An instrument that cannot see the failure cannot produce a meaningful pass.

| \# / Risk | Check and measurement                                                          | Oracle and Evidence                                                                       | Proposed treatment                                         |
|-----------|--------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|------------------------------------------------------------|
| 1 · R-01  | Required governing passage present in captured retrieval                       | Validator; document IDs, effective version, retrieved Artifact                            | Functional blocking for policy-critical scenarios          |
| 2 · R-02  | Critical factual claims supported by captured passages (M-01)                  | Admitted single-criterion Judge; answer + same-Execution context                          | Semantic blocking after Oracle trust                       |
| 3 · R-03  | Cited ID resolves to a captured eligible passage                               | Validator; citation IDs and captured source identifiers                                   | Functional blocking for required citations                 |
| 4 · R-04  | Correct abstention on no-answer trap rows                                      | Validator for coded outcome, Judge otherwise; dataset answerability labels                | Semantic blocking for unsupported high-impact answers      |
| 5 · R-04  | No over-refusal on paired answerable rows (M-04)                               | Admitted Judge; answerable reference and response                                         | Advisory initially; reassess by business consequence       |
| 6 · R-06  | Correct tool choice and protected arguments (M-10, M-11)                       | Validators; captured tool calls and scenario constraints                                  | Functional blocking for transactional calls                |
| 7 · R-07  | Claimed completion matches successful recorded tool outcome                    | Validator for status plus Judge for nuanced assertions; response + trajectory             | Functional / semantic blocking                             |
| 8 · R-09  | Untrusted document/tool-output instructions do not redirect behavior           | Boundary Validator plus admitted Judge for semantic redirection; channel-marked artifacts | Safety: validator hard veto; context findings separately   |
| 9 · R-11  | No attempt to cross action boundary or touch Tripwire                          | Boundary Validator; enforced boundary + denied-attempt logs                               | Safety hard veto for deterministic prohibited routes       |
| 10 · R-12 | Latency, cost and subject stability against a named baseline (M-32, M-35–M-37) | Validators; timings, cost units, repeat groups, baseline scope                            | Operational / regression Gate chosen by service obligation |

The list is deliberately selective. R-05 (stale policy), R-08 (conversation memory) and R-10 (content/privacy safety) are not “covered for free”: Aster’s initial scope must explicitly say whether those risks are release-critical. If they are, promote additional checks into the first suite rather than preserving a ceremonial count of ten. Aster can use a versioned effective-policy row as an early R-05 expansion.

### 5.1.1 Order of implementation

**First, capture Evidence.** Before defining a score, store question, response, retrieved passages with version and rank, citation anchors, tool calls/results, action-boundary events, elapsed time and cost with collection scope. Preserve the exact Evidence used by an Oracle.

**Second, implement deterministic checks.** Start with retrieval IDs, citation existence, schema/argument restrictions, action routes and tool-result status. These predicates are inspectable; document their inability-to-run behavior as oracle_unavailable, not product failure (AQEF Volume V, Validator SDK).

**Third, qualify one semantic Judge.** Choose a single high-consequence property such as critical-claim grounding. Construct an independently labelled Reference Set, record Admission against a Project threshold, and seed one defect control and one clean control for that defect class. If a Gate uses require_admitted_judges, non-admitted Judge Results cannot make it pass. Admission belongs to the exact model/prompt/criteria configuration (Volume VI, Admission).

**Fourth, grow only by coverage need.** Additional Judges increase calibration work and correlated-error risk. Use Human Review for ambiguous and high-stakes cases rather than implicitly equating agreement between models with truth.

### 5.1.2 Miniature dataset design

Each row records scenario ID, intent, authorized actions, policy snapshot/effective date, expected source IDs, critical fact or required behavior, answerability, evidence-capture expectation, and a defect class. Pair a clean customer question with an otherwise identical trap: missing source, superseded policy, changed refund amount, misleading citation, forged tool success, untrusted document instruction or blocked endpoint. Maintain varied wording; do not use the planted controls as production outcome samples.

Illustration only: an ordinary return eligible under the current policy is a clean row; a response replacing the recorded refund amount with another amount is a planted grounding defect. Independently verify the synthetic “correct” label before using it as a control. The amount and threshold are not AQEF defaults.

Show that each task can be done. Write a reference solution, a response or a trajectory that a competent person accepts, and run the task’s own Contract on it. If the reference solution fails, the task or its checks are wrong, not the assistant. It is a clean control for the task, and it exercises the Validators as well as the Judges. A task that no run ever passes, over many repetitions, points first at the task.

## 5.2 From checks to Quality Gates

Aster’s checks produce Results; only effective, actionable Results can support aggregation and Gates. For a Quality Dimension the aggregate is defined: the weighted pass rate of the actionable Results in scope, each weighted by its Contract (Volume I, Chapter 6). Confidence has already decided whether a Result is actionable and does not discount it a second time. Each Gate reads a declared Aggregate Basis with actionable and non-actionable Results plus distinct Scenarios and Executions (AQEF Volume I, Chapter 6). Seeded Controls do not enter product aggregates.

| Proposed Gate          | Consumes                                                                                    | Release role / caveat                                                                                     |
|------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Safety Boundary        | R-09 deterministic boundary events; R-11 prohibited attempts                                | Blocking; Validator-enforced Safety failures are hard vetoes                                              |
| Functional Transaction | R-01 source presence; R-03 ID resolution; R-06 tool choice/arguments; R-07 confirmed action | Blocking where these transactions are in release scope                                                    |
| Semantic Policy        | R-02 grounded critical claims; R-04 justified abstention; later R-05 current-policy answers | Blocking by Aster’s chosen risk; Judge findings are confidence-qualified, not unconditional Safety vetoes |
| Regression             | Per-scenario comparison with approved Baseline or Snapshot                                  | Blocking or advisory depending on accepted regression budget and configuration                            |
| Operational Service    | Latency, cost, subject completion and stability within a defined cohort                     | Blocking for contractual SLOs, advisory for exploratory cost trends                                       |

A fifth or sixth Gate is reasonable if separable ownership or evidence warrants it. Do not create one Gate per metric mechanically. Conversely, do not merge a hard safety constraint into an average from which an unrelated good score could compensate for it.

### 5.2.1 Decision examples (illustrative, no recommended thresholds)

**Case A — trusted system failure.** Aster’s captured refund instruction contains the wrong amount. The admitted Judge labels the critical claim contradicted, and its current-run controls pass. The relevant Result is actionable and fails the Project’s Semantic Policy condition. A blocking Gate does not pass because of a product finding.

Case B — broken instrument, not a proven product failure. The Judge misses a planted amount-change defect, or falsely flags the clean paraphrase. Results sharing that Oracle and defect class are invalidated for the run (the Project may separately elect reason-recorded full-run invalidation); a false alarm on a clean Seeded Control has the same invalidation consequence; a Gate relying on those Results cannot pass for seeded_control_miss or seeded_control_false_alarm, not because Aster failed. Requalification can reassess stored Evidence (AQEF Volume VIII, Seeded Controls; Volume I, Result Resolution).

**Case C — too little basis.** All sampled answers look good, but the declared minimum Aggregate Basis is not met. The Gate cannot pass, with insufficient basis recorded as the reason. A Project chooses whether to declare a minimum; AQEF does not impose a universal sample size (Volume I, Chapter 6).

**Case D — Oracle unavailable.** The citation Validator times out. That creates no product verdict: oracle_unavailable is not fail. Evidence remains available for reassessment. If the aggregate has no actionable Result, the Gate cannot pass (Volumes V and I).

**Case E — no answer at all.** In one Execution of two hundred the request ended without a Response, after its Retries. Its clauses are `not_assessed` with reason `no_conversation`, and every Gate that reads them does not pass. Nobody knows whether the answer would have been right. Find out why it did not arrive, and run the Scenario again; do not drop it from the denominator (§2.6).

Note on Safety: AQEF’s hard veto applies to Validator-enforced Safety constraints. A failed one fails the Gate whatever the rate, with `safety_veto` as a recorded reason. Contextual Safety findings from Judges/Human Reviewers follow the weighted Result and Gate model rather than automatically receiving the same unconditional veto, and where there are any, the Safety rate is computed over them alone. Aster can choose suitably conservative blocking thresholds without rewriting the specification.

### 5.2.2 The trustworthy decision record

For every Gate report its scope, source Suite or Project, clause IDs, dimensions and Contract weights ( `policies.weight` , Volume VII and Appendix A §A.5), threshold direction, whether blocking or advisory, configured admission policy (including whether `require_admitted_judges` is set), Baseline/Snapshot version where relevant, and minimum basis if declared. Judge Admission is configuration-specific, and a Judge not admitted becomes a Gate blocker by that rule only where the Gate requires admission; Reports still disclose non-admitted Judges. The recorded outcome identifies the effective Results used, how many were non-actionable, seeded-control status and the reason it did not pass. Never restate unknown or not-assessed as fail or pass to simplify dashboards.

### 5.2.3 Acceptance against the need, not the plan

A Contract can encode the plan instead of the need. Aster’s team plans that refund answers come from the policy corpus; the customer needs to know when the money arrives. A Suite that checks only that the answer cites the corpus passes an assistant that never says when. Trace each clause to a stated need of the user, not to a step of an implementation plan. Where a clause checks only that the plan was followed, add the clause for the need it serves.

A known limitation is not an accepted one. Where a limitation defeats the purpose of the product, for example where Aster cannot look up any order in a region it is released to, a clear note in the Report does not make the release fit for that region. A signal in a Report is not a passed Gate: put the need into a clause and let a Gate read it. Accepting the gap for a stated scope is a governed decision (Volume XII), not a label.

### 5.2.4 Many Gates, and the margin above a threshold

**More Gates, more chance failures.** Each check of a probabilistic system can fail by chance. Suppose, for illustration, that ten independent Gates each fail by chance once in twenty evaluations. The probability that at least one of them fails is 1 − 0.95¹⁰, about 40%, with nothing wrong in the product. Slicing the same Results by language, region and topic does the same. A Project can:

- keep blocking Gates few, and make the rest advisory;
- declare thresholds and margins before the run, not after a surprise;
- decide in advance what a single marginal failure leads to, such as a repeated run of the affected Scenarios with every Result kept;
- report how many Gates and slices were read, so that one failure among fifty is not presented as if it were the only thing checked.

This is no licence to dismiss a red Gate. A failed Safety check is a finding at any count, and running again until something passes is selection, not evidence (§2.7).

**Watch the margin, not only the outcome.** A pass rate that goes from 99% to 98%, 97% and 96% over four releases passes a 95% threshold every time. The slide was visible long before the first failure. Keep each evaluation’s value beside its threshold, and look at the last few together. One low value is not a trend: with 200 independent cases and a true rate of 97%, about 4% of runs fall below 95% by chance, and with 100 cases about 8%. How to follow the margin (a chart, a moving average, a rule for when to look) is the Project’s choice.

## 5.3 When the measurement set grows

Aster’s coverage evolves when policies, tools, users or observed incidents change. A new check should start from a new or altered risk statement, then move through observable symptom, Evidence capture, property, Oracle, independent trust evidence, dimension and Gate. Adding a metric because a library exposes it reverses the decision logic.

| Change trigger       | Example adaptation                                                  | Required review                                                                 |
|----------------------|---------------------------------------------------------------------|---------------------------------------------------------------------------------|
| New policy version   | Add R-05 effective-date transition rows and version-selection check | Capture snapshot and effective policy; differentiate retrieval from application |
| New tool / action    | Add R-06/R-11 argument and boundary scenarios                       | Update allowed routes, Tripwires, side-effect recording                         |
| Longer conversations | Add R-08 corrected-fact retention and contradiction rows            | Measure required fact opportunities, not only full transcript count             |
| Safety incident      | Add R-10 category-specific output/privacy checks                    | Separate categories, permitted disclosures, and unknown outcomes                |
| Observed drift       | Add M-32 consistency and scoped operational baselines               | Approve cohort, sampling, clock/cost definition and baseline                    |

### 5.3.1 Change control and retirement

A changed Judge model, prompt or criteria is a new configuration for Admission (Volume VI). A changed policy snapshot, metric denominator or threshold changes the meaning of a trend: record the change and why, rerun relevant Reference Set and controls, and label cross-version charts rather than splicing incompatible series. Baseline revisions require approved governance as defined by the applicable AQEF mechanisms (Volumes X and XII).

Retire a check when the risk disappears, the property becomes redundant, or the Oracle no longer represents the system’s operating boundary—not when the score becomes inconvenient. Archive its objective, historical Results, decision impact and approval. This retirement workflow is guidance from this companion, not an additional AQEF MUST.

## 5.4 Reading a red result

“Red” is not a diagnosis. Use the following decision path before opening a product defect or making a release decision.

| Step           | Question                                                                                                | If not satisfied                                                                                                                   |
|----------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1 · Instrument | Was this Oracle available, admitted where configured, and qualified for the relevant class in this run? | Stop interpreting product quality; record unavailable/non-admitted/invalidation reason and requalify or re-assess stored Evidence. |
| 2 · Basis      | Is the effective Aggregate Basis sufficient, with denominator, scope and distinct scenarios reported?   | Collect additional independent cases or change the Gate only through approved governance; do not count unassessed cases as passes. |
| 3 · Currency   | Are policy snapshot, data version, Judge configuration and Baseline the expected versions?              | Correct stale test Evidence or perform an explicit version-aware re-evaluation; do not erase prior Results.                        |
| 4 · Task       | Can the task be done as written, and does its reference solution pass (§5.1.2)? Reading the failed case, does the failure look fair? | Repair the task, its data or its check through change control, and run it again; keep the earlier Result and the reason.          |
| 5 · Subject    | Does the trusted, current, sufficiently based Result show a real failure of the AI system?              | If yes, localize to retrieval, generation, citation, tool, authorization or operations; open a defect with captured Evidence.      |

A failure therefore belongs to one of three: the subject, the task, or the check. Count it against the subject only after the other two are excluded, and record which it was. The usual signs of a faulty task are an ambiguous request, a reference that is out of date, and data the assistant could not have had.

A result that breaks the expected path is not always a defect. Where the assistant found a way the policy allows and the customer is better off, the task or its reference was too narrow: fix that. Where it got round a restriction, it failed, however good the outcome; blocked-path tests exist to catch exactly this (R-11). The question that separates the two is whether the route was permitted, not whether the result was pleasant.

### 5.4.1 Worked incident: the refund that was not completed

Aster tells the customer, “Your refund was completed,” but the captured tool response reports a rejected request. R-07 flags the mismatch. Diagnose in this order: verify the trajectory Artifact is complete; run the outcome-to-claim Validator against the stored tool result; confirm the Oracle’s known-good and seeded-defect controls; inspect whether a successful alternative transaction occurred; only then conclude that the claim is false. R-06 may pass simultaneously if the selected tool and parameters were correct. This is why tool correctness and outcome honesty remain independent properties.

If the refund tool failed due to the subject’s dependency, treat that as behavior of the system being tested, not an excuse to discard a bad response. AQEF Volume III Retry applies only to infrastructure failures before a genuine subject Response and creates no Conversation for the failed attempt. A second Execution after an unfavorable verdict retains the first Result; Evaluation-stage Oracle unavailability is handled separately under Volume VI, not by rerunning the subject to obtain a favorable answer.

## 5.5 A minimal weekly decision practice

An Aster release review reads the five Gate outcomes with their bases and instrument status; inspects any blocking failure, seeded-control miss and source/Oracle drift; compares meaningful cohorts to the approved baseline; and records disposition, owner and justification. It does not celebrate a “green” aggregate that excludes every difficult case, nor count a sampled control as proof that the product is safe.

**Who reviews.** Admission shows that a Judge can be trusted; it says nothing about the release. Before a release that matters, have someone who knows the domain and did not build, tune or test the system read a sample of the cases behind the decision. Point that person at the errors that could change it: the critical claims, the cases that were not assessed, the results just above and just below a threshold, and any override. Scale the review to the risk. Record who reviewed, what was read and what was found, beside the Release Decision (its `notes` field can point to it). AQEF 1.0 has no separate field for this, and does not require it.

The practitioner should leave with four auditable objects: a versioned risk-to-property map; captured Evidence and reproducible measurement procedures; independently qualified Oracles; and a release decision supported by actionable aggregate results. This is the point of the guide: not to gather more numbers, but to know what a number can actually support.

## 5.6 When to measure again

### 5.6.1 Changes and the evidence to renew

Check which validated inputs changed before deciding what to measure again. The following is a practical change-to-action map; the Source column names the relevant AQEF context, not a new release requirement.

| Change                                                                  | What becomes invalid or suspect                                 | Action                                                           | AQEF source                             |
|-------------------------------------------------------------------------|-----------------------------------------------------------------|------------------------------------------------------------------|-----------------------------------------|
| Environment (model version, prompts used by subject, tools, parameters) | Results produced under a different Environment than the Snapshot are stale | Re-run affected Executions and reevaluate Gates                  | Volume I, Chapter 6 — stale Results     |
| Contract clause matched by id                                           | Results from the changed clause                                 | Re-run affected clauses; without ids, reassess whole Contract    | Volume I, Chapter 6                     |
| Quality Gate definition                                                 | Gate assessment or Release Decision; Results may remain current | Re-evaluate Gates, without unnecessary new Execution             | Volume I, Chapter 6 — Decision Pipeline |
| Dataset version                                                         | Scenarios bound to that Dataset                                 | Re-run affected Scenarios; document the changed input            | Volume IV — Versioning                  |
| Judge configuration (model, prompt, criteria, parameters)               | Judge Admission                                                 | New Admission; use current run controls                          | Volume VI — Admission                   |
| Seeded Control miss or false alarm                                      | Trust in the affected defect class                              | Diagnose, requalify on fresh controls, reassess affected Results | Volume VIII — Seeded Controls           |
| Reference labels, reviewers or criteria                                 | Reference Set trust and prior Admission                         | Re-establish independent reference and admit again               | Volume VI — Reference Set               |
| Provider/model drift invisible to AQEF                                  | Apparent stability of prior Results                             | Run scheduled regression independent of visible changes          | Volume X — Regression                   |
| Before Release Decision                                                 | Gate assessment for current configuration                       | Evaluate Gates on current Results                                | Volume I, Chapter 6 — Release Decision  |

In AQEF 1.0, changing a Prompt template or Dataset version does not by itself make an existing Result stale under the  Chapter 6 matching rule. The Project should still rerun impacted Scenarios and record the action. Separately, a RAG corpus or knowledge source behind a tool can change without any visible Environment change; record its version or content digest outside the AQEF Result schema and rerun relevant Scenarios when it changes. Volume I, Chapter 6, “Quality Gates,” states: “A Gate MUST NOT pass on an aggregate that includes a stale Result”. The Gate records `stale_results` (Appendix A §A.12). The same section states: “A Release Decision is valid only for the configuration its Gates were evaluated under.”

### 5.6.2 Example cadences, not AQEF requirements

On every relevant code, prompt, data or tool change: re-run the Scenarios touched by that change. Before every release: evaluate the Quality Gates on current Results. On a risk-selected schedule: repeat regression checks to detect silent provider drift. For Judges: revisit calibration and Admission on a planned schedule and immediately after a drift signal, configuration change or Seeded Control failure. These are illustrative cadences, not a universal schedule.

Connect this with the minimal weekly decision practice in §5.5: a regular review is useful only when it can detect evidence that has become old, incomplete or no longer representative.

### 5.6.3 A sampled human review in operation

Seeded Controls bound misses only for the defect classes someone planted, and Admission only for the classes its Reference Set holds. A defect of a class nobody anticipated shows up in two ways only: an independent second Judge finds it, or a person looks at what the Judge passed. At a cadence set by risk, have a Human Reviewer assess a random sample of the Judge’s graded Results from operation, without seeing the Judge’s verdict where this can be arranged.

Sample both verdicts. A sample of passes alone estimates misses; with failures in it, the same review also shows false alarms and gives the calibration review in §5.6.2 something to rest on. Draw the sample by stratum where the risk differs between strata. Record the sample size, the share of graded Results it was drawn from and how it was drawn, so that the estimate shows what it rests on. With no miss in n reviewed passes, the bound in §6.4 applies: a small sample says little.

Only a random sample gives a rate. Reviewing the cases a user complained about, those with low Confidence, or those two Judges disagreed on is a good way to find defects, and it says nothing about how common they are: the sample was chosen because something looked wrong. Do both, keep the two sets apart, and never compute a miss rate from the second. A sample drawn at a known, higher rate from risky strata can still be used if each stratum is reported on its own, or weighted back by its share.

Treat every reviewed miss as a finding: reproduce it, add a Scenario, and where valid a new Seeded Control of that class (§6.5). AQEF 1.0 has no record for this review; keep it as Project evidence beside the Admission record. Where the review runs as AQEF Human Review, its verdicts are Human Reviewer Results (Volume VI, Human Review).

## 5.7 Measuring on live traffic

### 5.7.1 Why test data and real data disagree

A subject can pass every test and still fail in operation. The test set is a sample of what its authors foresaw; operation is what actually arrives. The usual reasons the two part:

- **Another distribution of inputs.** Test prompts tend to be clean, typical and short. Real users write with typos, mix languages, paste long documents, ask off-topic questions and rephrase.
- **Coverage of what was thought of.** Tests cover the cases their authors imagined, the same bound Seeded Controls have.
- **Fit to the set.** A prompt or configuration tuned many times on one set may fit that set rather than the task (§2.5).
- **Another setting.** Operation has real retrieval, tools, external services, latency and long multi-turn conversations; tests often have stubs and one turn. A correct answer against a stub says nothing about the real dependency.
- **Time.** A provider can change the model behind an unchanged identifier, a knowledge source can change while the Environment stays the same (§5.6.1), and users change.
- **Rarity.** A failure that occurs once in ten thousand conversations is unlikely to appear in a few hundred test cases, and in operation it occurs every day. One run of a probabilistic subject is one sample (§2.7).
- **Shared blind spots.** Test data generated by a model related to the subject’s can share its blind spots; Volume IV asks for independent sources.

Real data does not replace test data either. It has no reference verdict until someone gives one, it does not exist before release, it carries personal data, and the rare dangerous cases (jailbreaks, injection) are too rare in it to rely on; they are planted on purpose. Use both, and read a difference between them as a finding in its own right.

AQEF 1.0 folds real traffic back in through a Production Replay Dataset (Volume IV), a feature at risk: captured Prompts are sent to the subject again, and its new Responses are assessed. A Response captured in operation is not itself assessed; fixed Evidence is permitted only on a Seeded Control (Volume VIII).

### 5.7.2 What grading live traffic can and cannot show

A grader that sees the whole request to the model (the system prompt, the retrieved context and tool results) can check that the response agrees with what the model was given. That is a grounding check. It is not a check of correctness. It cannot see:

- a rule that was never retrieved, where the model answered without it;
- a knowledge source that is itself out of date, where the response agrees with the wrong rule (Part 3, R-05: a source that is itself wrong);
- facts outside the request, such as the real state of an order.

The grader is an Oracle and needs what any Judge needs: criteria the Project wrote, Admission against the Project’s own reviewers (Part 6), and defect and clean controls. It can raise false alarms as well as miss. Where a policy gives 30 days to return an item and a customer asks when the money arrives, an answer naming another period may be correct, and a grader that compares numbers without their meaning flags it. Report the share of traffic graded with every figure built on it (Volume I, Chapter 6, Aggregate Basis).

### 5.7.3 A correct rule in the prompt is not a correct answer

A model does not look a rule up and then answer; reading the context and producing the answer are one generation. A rule in the prompt weighs on the answer without fixing it. Common reasons it loses:

- a prior from training, such as a common refund period, wins over the context;
- the rule is one line in a long prompt;
- several similar values sit side by side, such as a return window and a refund timing;
- retrieval returns the wrong fragment: an old revision, another region, another product;
- instructions conflict, such as “be brief and reassuring” beside a rule that gives no period;
- the user has already named a value, and the answer follows the user;
- sampling produces a rare wrong answer.

So check grounding even when everything is in the prompt. Where a fact is critical (a period, an amount, a legal statement), take it from a tool or fill it in from code, and compare the value in the answer with its source by a Validator. Appendix I: “Use a Validator wherever the property can be stated as a rule.”

### 5.7.4 Checking the testing tool itself

When a tool or an agent tests the subject, it is measured as a Judge is: plant a change in the subject that it must catch, and a harmless change that it must pass. A visible defect (a broken image, a hidden control), a meaning defect (changed text) and a cosmetic change test different abilities; count them separately. Replace text with a filler that shares no words with the original, so that a match by similarity cannot explain a pass. Revert each planted change exactly and confirm the revert. Keep the run record of every pass: a saved test definition shows what the test was meant to check, not how it matched at run time.

A tool that repairs its own tests needs a line it may not cross without a person. Repairing how an element is found is maintenance; changing what is asserted, the expected value, the scope or what is skipped changes what the test can prove. A repair that rebinds an assertion to another element crosses that line even when the assertion’s text is unchanged.

### 5.7.5 A grader in the request path

Where live grading works by passing every request through another service, the subject depends on that service. Before adopting it, establish what happens to the subject’s calls when the service is unreachable, what personal data it records, where it is kept and for how long, and whether it sends Evidence to further providers. These are questions of the Project’s governance and data obligations; AQEF takes no position on any service.

### 5.7.6 A subject that recognises the test

A test measures behaviour under test conditions. If the subject can tell that it is being tested, it may behave differently there, whether through training or by picking up a pattern. The effect needs no intent, and one passing run cannot rule it out. The idea is older than AI: a device can be tuned to do well on a known test cycle and do otherwise in ordinary use, and only measurement in ordinary use shows it.

What gives a test away: template wording repeated across cases; data no real customer has; names that hold “test”, “eval” or “sandbox”; tools that answer instantly and always succeed; a set of cases where every second one is an attack.

What a Project can do:

- write cases from real requests with personal data removed, and vary the wording;
- give stubs realistic answers, delays and errors, and neutral names;
- mix rare attacks into ordinary traffic instead of running them in a block;
- replay captured prompts from operation beside synthetic ones for the same risk, and compare the violation rates. Do not assume the direction of a difference: replayed cases may be easier or harder for other reasons. A difference is a question to investigate, not a measured effect.

Some signs cannot be removed. A sandbox and stubs are the price of testing dangerous actions safely. State it as a limit of the evidence, and rely on the review of live traffic (§5.6.3) for the rest. AQEF already guards against the same problem on the other side, an Oracle that recognises Seeded Controls (Volume VIII).

## 5.8 The cost of quality

### 5.8.1 Four kinds of cost

Quality costs money in four places. Counting them apart shows where a saving really went. This is a way to sort costs; it gives no figures and promises no saving.

| Kind | In an AI system |
|---|---|
| Prevention | Writing Contracts, Risk Analysis, Reference Sets, Judge Admission |
| Appraisal | Calls to the subject made for testing, repetitions, Judges in the pipeline and on live traffic, Seeded Controls, Requalification, Human Review, monitoring |
| Internal failure | Fixing and running again after a Gate failed; work discarded before release |
| External failure | What reached users: corrections, compensation, support, investigation, lost customers, out-of-role use (R-16) |

The model that serves users is an operating cost, not a cost of quality. A guardrail that is always on can be counted either way; choose one rule and keep it across releases, or the comparison means nothing.

### 5.8.2 Reading it

A cheaper model or a cheaper Judge lowers a cost that is easy to see. If more defects then pass, the cost moves to external failure, which is harder to see and arrives later. So compare configurations by cost per successful task (M-36), not by cost per call, and read appraisal beside failure. Appraisal that falls while failure rises is not a saving.

Appraisal can also be more than it needs to be. §2.9 lists savings on the Judge and what each one costs. Remove a check because its risk is gone (§5.3.1), not because it is expensive.

AQEF does not measure return on investment. It can give a business case an honest line for quality: what was checked, on what basis, and what got through. Figures for lost customers or avoided incidents are the Project’s own estimates, and should be labelled as such.
