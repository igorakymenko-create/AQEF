# AQEF Conformance Test Specification

**Status:** Candidate Recommendation 2 (1.0-CR2). Tests for AQEF 1.0-CR2.

**License:** CC BY 4.0, as the specification.

## 0. Introduction

### 0.1 Purpose

The AQEF specification states what a conformant implementation MUST do. This document
states how to check it. Each test names the requirement it checks, the configuration to
start from, what to do, and what an implementation that meets the requirement does in
response.

This document contains no requirements of its own. Where a test and the specification
disagree, the specification is right and the test is wrong. Its normative words (MUST,
SHOULD, MAY) appear only inside quotations from the specification.

### 0.2 What a test result means

A test that passes shows that an implementation behaved as the specification requires
in that one situation. It does not show that the implementation is conformant: no finite
set of tests can. A test that fails shows that it did not. An implementation's
Conformance Statement (AQEF §10) says which capabilities it claims; this document says
how each claim can be checked, and a test report says how the checks came out.

Working Drafts 8 and 9 were run against a reference implementation, built from the
specification text by a party that had not seen these tests. Working Drafts 9 and 10
revise what those runs showed to be wrong or missing in the tests, rather than in the
implementation or the specification. Tests may be revised again as other
implementations are run.

### 0.3 Scope of this draft

This draft covers the non-negotiable core of AQEF Conformance (§10): the five logical
layers and the seven Fundamental Principles, and the path every conformant
implementation takes from a configuration to a Release Decision. It also covers every
scoped capability (§10, Conformance Statement), in Sections 20 to 26, each test tagged
with the capability's identifier; CI/CD tests are in Section 14. Capabilities the
specification reserves for a later version (AQEF §0, Reserved) have no tests of their
own; CT-CFG-028 checks that they are rejected. Section 90 shows,
requirement by requirement, what is covered.

### 0.4 Versioning

This document is versioned separately from the specification. Each version names the
specification version its tests were written against. A test is revised, not reused,
when the requirement it checks changes.

### 0.5 Structure

| Section | Content |
|---|---|
| 1 | Conventions: test format, outcomes, verification methods, test harness, isolation, test report, review of Inspection and Declaration |
| 2 | Fixtures: the base configuration, the scripted subject and Judge, postcondition fixtures, harness self-test |
| 10 | Configuration and Definition |
| 11 | Execution and Evidence |
| 12 | Assessment |
| 13 | Decision: aggregation, Quality Gates, Result Resolution |
| 14 | Release Decision and Governance |
| 15 | API behavior: pagination, deletion, a published JSON Schema |
| 16 | Admission of Judges |
| 20 | Capability `human_review` |
| 21 | Capability `multi_judge` |
| 22 | Capability `seeded_controls` |
| 23 | Capability `action_boundary` |
| 24 | Capabilities `dataset:<source>` (`generated`, `production_replay`) |
| 25 | Capabilities `plugins:<type>` |
| 26 | Capabilities `cli`, `sdk:<language>`, `reference_ui` |
| 90 | Traceability: requirement → test |
| `harness/` | Harness Contract: a separate document specifying the test infrastructure (1.4) |

### 0.6 Changes

**1.0-CR2** accompanies AQEF 1.0-CR2.

- **Tests added:**
  - CT-DEC-025, CT-DEC-026: the value of a dimension's aggregate, on Results that fix it;
  - CT-DEC-028: a Baseline on an Execution, and on one Result;
  - CT-DEC-029: every other aggregate is documented;
  - CT-ASM-021, CT-ASM-022, CT-DEC-027: skipped clauses and Executions without a
    Conversation are recorded and counted;
  - CT-DEC-030, CT-DEC-031: when a skipped clause blocks;
  - CT-ASM-023: a Constraint that finds nothing to check does not pass;
  - CT-ASM-024: a failing Validator does not stop the others;
  - CT-CFG-030: `agreement` is rejected as a `confidence_source`;
  - CT-MJG-010, CT-MJG-011: a voting panel's Confidence, and an independence panel's
    declared threshold;
  - CT-MJG-012: a panel's clause that was never assessed has a Result too;
  - CT-SCT-016: an Oracle is not told the answer;
  - CT-ABD-009: a boundary attempt counts even where the Execution does not finish.
- **Tests revised.** CT-TTP-001 requires the Regression Gate to fail for `threshold`:
  a Gate that failed because it compared nothing used to pass this test. CT-DEC-019
  requires `safety_veto`. CT-DEC-009 names the Results that do not block.
  CT-ASM-017 separates a check the implementation runs itself, where nothing changes, from
  one it does not control, such as a remote plugin, where no implementation can see a model
  call. A review of the reference implementation failed it on the earlier text.
  CT-MJG-007 quotes the revised text.
- **Scripted subject** gains `SR-DOWN` and `SR-JSON` (2.2), and `SR-CALL-DOWN` (23).

**1.0-CR1.10** accompanies AQEF 1.0-CR1.10. No test changes: AQEF 1.0-CR1.10 is editorial.

**1.0-CR1.9** accompanies AQEF 1.0-CR1.9. No test changes: AQEF 1.0-CR1.9 is editorial.

**1.0-CR1.8** accompanies AQEF 1.0-CR1.8. No test changes: AQEF 1.0-CR1.8 is editorial.

**1.0-CR1.7** accompanies AQEF 1.0-CR1.7. No test changes: AQEF 1.0-CR1.7 is editorial.

**1.0-CR1.6** accompanies AQEF 1.0-CR1.6. No test changes: AQEF 1.0-CR1.6 is editorial.

**1.0-CR1.5** accompanies AQEF 1.0-CR1.5.

- **CT-PLG-005** quotes Volume XVI's corrected opening. R-0121 in the MUST inventory
  carries the new text.
- **CT-ASM-014** states that its fallback route applies where a Validator that raises
  cannot be registered. A Validator Plugin that raises fails Volume XVI's registration
  check. Found against an implementation that offers Validator Plugins.

**1.0-CR1.4** accompanies AQEF 1.0-CR1.4, which changes no requirement.

- **CT-DSR-006 corrected.** Its variant gave `s-greeting` F-BASE's `prompt`, whose
  template is `{{query}}`. A replay Row has no Variables, so an implementation could
  reject the variant for the missing Variable and pass without enforcing the rule. The
  variant now carries a template with no Variables. Found by running the test against an
  engine with the rule switched off.

**1.0-CR1.3** accompanies AQEF 1.0-CR1.3. It revises the tests of two features at risk,
and corrects the wording of three tests.

- **CT-DSR-006 added**: a Production Replay Scenario carries no `prompt`
  (`dataset:production_replay`). It traces R-0457, added in 1.0-CR1.3.
- **CT-REL-024** also traces R-0458, added in 1.0-CR1.3: an implementation that claims
  `ci_cd:<platform>` offers the read of a stored Gate evaluation, which the test's
  pipeline uses to read its own GateResult back after the override. No new test.
- **CT-SDK-002 clarified.** The "times" it does not compare include measured durations,
  such as a latency Artifact.
- **CT-DSR-001 and CT-DSR-002** name their starting configuration for the rejection
  tests: the same Dataset with a complete `generator`, or a complete `capture`.

**1.0-CR1.2** accompanies AQEF 1.0-CR1.2. AQEF 1.0-CR1.1 changed no test, so the CTS
had no 1.0-CR1.1 of its own.

- **CT-SDK-001 clarified.** A documented CLI command may map to a REST operation the
  implementation documents beyond Appendix C. The test checks that the CLI adds no logic
  of its own, not the extent of the implementation's API. Found by a reviewer, who could
  not decide between the Action ("the REST operations of Appendix C") and Expected ("a
  REST operation").

**Candidate Recommendation 1 (1.0-CR1)** accompanies AQEF 1.0-CR1. The CTS takes the
specification's version from here on.

- **Reserved capabilities.** CT-CFG-028 now checks that an implementation rejects a
  Dataset with `source: synthetic`, or with any entry in `mechanisms`. Both are reserved
  in AQEF 1.0. `CT-CFG-025.24` stays, and is `NOT_APPLICABLE` for every implementation
  of 1.0.
- **Test Types are not a capability** (AQEF §10):
  - CT-TTP-001 moves to Section 13 and becomes `core`;
  - CT-TTP-002 moves to Section 23, under `action_boundary`.

  Their IDs are kept.
- **Tests added**, from an independent reading of the capabilities no implementation
  has built:
  - CT-DSR-005: a malformed generation produces no Dataset version;
  - CT-PLG-008: a Judge Plugin's Result without Confidence assesses nothing;
  - CT-ABD-008: the implementation documents its boundary pattern syntax.
- **Tests corrected**, where they asked more than the specification:
  - CT-PLG-003: transport and authentication data are not inputs;
  - CT-SDK-002: an error's presentation is not compared;
  - CT-RUI-001: data the implementation sets is not compared.
- **CT-REL-024** gets a case with two failed Gates, one overridden.
- **F-ACT** gives its tool parameter as a JSON Schema (AQEF §A.2, TypeDef). It also
  states that its boundary patterns are written in the implementation's syntax.

**Working Draft 10** covers AQEF 0.41.5, and closes what the final run of Working
Draft 9 left open.

- **Tests added.**
  - CT-CFG-029: the rules a full load enforces are enforced on every operation that
    changes configuration, one case per kind of operation. Working Draft 9 checked them
    only through full loads, so a defect that skipped them on a single Scenario's
    change went unseen.
  - CT-API-003: a JSON Schema an implementation publishes as Appendix B's meets B.1
    and B.2 (0.41.5).
- **Test revised.** CT-ASM-014 can now be run on an implementation whose Custom
  Validators cannot fail. A built-in Validator whose target is absent from the
  Evidence "lacks something it needs" (Volume V), and so cannot complete its check.
- **Harness Contract 0.7.**
  - A review record may decide `NOT_APPLICABLE` where the test's **Expected** names
    that outcome.
  - A review by a reviewer that cannot sign, such as an AI system, is signed by the
    person who commissioned it, through an attestation naming the reviewer.
  - Version numbers in the schemas and examples, left at 0.5 by version 0.6, now read
    0.7.

**Working Draft 9** follows the first run of these tests against an implementation, and
covers what AQEF 0.41.2 to 0.41.4 added.

- **Tests added.**
  - CT-CFG-026: a Gate that no clause can feed is rejected at load.
  - CT-CFG-027: a lower level cannot loosen a higher level's `validator_composition`.
  - CT-CFG-028: a Dataset mechanism the implementation does not claim is rejected.
  - CT-ASM-020: a Custom Validator's `expected` in a form the implementation does not
    accept is rejected.
  - CT-DEC-024: a Gate with no `actionable` Result fails with `insufficient_basis` and
    `value: "not_computed"`.
  - CT-REL-038: Audit records actions that change state, and reading the audit log
    does not change it.
  - CT-REL-039: a Team binding, where an implementation has one, denies access outside
    the Team.
- **Tests revised where they asked more than the specification does.**
  - A rejection is no longer required to name its cause, since the specification says
    nothing about what an error contains (1.5). CT-CFG-025, CT-REL-010, and CT-REL-011
    change with it.
  - CT-EXE-012 checks the subject's latency, not the request: the specification's
    "exact request" is a tool call's (Section 23). It no longer assumes that an
    implementation adds less than a fixed overhead.
  - CT-REL-019 and CT-REL-033 read a Principal's kind where the implementation records
    it. A Release Decision has no field for it.
  - CT-SCT-006 gives `reference_oracles` as JudgeConfigs (Appendix A §A.1).
  - CT-ASM-016 gives `cts-len`'s `expected` in the form the implementation documents
    (Appendix A §A.5, 0.41.2).
  - CT-ASM-019 uses a scripted Judge, `J-PASS-90-A3`, that reports how many assertions
    it assessed, where the implementation's Judge interface carries a count.
  - `CT-CFG-025.24` belongs to `dataset_mechanism:edge_cases` (0.41.4).
- **Conventions.**
  - Every test that expects a rejection first loads its unchanged starting
    configuration as a setup check (1.6).
  - The Principal that loads fixtures holds the Permissions loading needs (14.1).
  - The fields of a Release Decision that the implementation sets itself need not be
    sent (14.1).
  - `ADM-PASS` names registered Persons in `labelled_by`.
  - 1.2 adds a third ground for `NOT_APPLICABLE`.

**Working Draft 8** covers what AQEF 0.40 to 0.41.1 added: clean controls, and the
Admission of Judges.

- **Tests added.** CT-SCT-009 to CT-SCT-015 and CT-MJG-009, for clean controls: their
  configuration, a passed control, a false alarm and what it invalidates, confirmation
  of cleanness, requalification after a false alarm, `halt_run`, and the quorum. Section
  16, CT-ADM-001 to CT-ADM-007, for Admission: who records it, what a record must hold,
  `admitted` against the threshold, the most recent record deciding at the Gate and in
  the Report, a changed Judge, a panel, and the reasons a Gate lists. Clean controls
  have tests of their own; CT-SCT-001 to CT-SCT-008 and CT-DEC-015 to CT-DEC-018 still
  test defect controls, unchanged.
- **Tests revised.** CT-REL-035 checks the sixth signal, `unadmitted_judges`. CT-SCT-008
  quotes the revised Requalification rule. CT-SCT-004 belongs to `seeded_controls`
  alone: confirming a control needs a Person holding `review`, not the capability
  `human_review`, which is about Human Reviewers as Oracles.
- **Fixture corrected.** F-SEED-V confirmed its planted farewell with a
  `forbidden-content` Validator, which fails when the farewell is present, while
  Appendix A §A.4 makes a confirmation pass when the Evidence is as the control
  declares. It now uses a `schema` pattern that passes when the farewell is present, so
  CT-SCT-003 and CT-SCT-004 expect what the specification says.
- **Inventory.** `_inventory/must-inventory-v041-additions.md` adds R-0432 to R-0441;
  eight revised rows keep their IDs (Section 90).

**Working Draft 7** answers a feasibility review of Working Draft 6: whether an
independent developer can carry out each test without asking the author.

- **Review.** Inspection and Declaration tests are decided by a checklist with recorded
  evidence, and a disputed outcome goes to a second reviewer (1.8).
- **Waiting.** A test that waits for a timeout has a stated budget and watches for an
  event instead of sleeping (1.6); CT-HRV-003, CT-HRV-005, CT-REL-025, and CT-EXE-012
  are bounded accordingly.
- **Tests revised.** CT-ASM-014 may use a documented fault hook; CT-DSR-003 names how
  regeneration is requested and is `NOT_APPLICABLE` where it is not offered; CT-PLG-005
  calls its repeated runs a sampled check, not a proof.
- **Harness Contract.** The test infrastructure is specified in a separate document,
  `harness/` (1.4). Requirement states in a test report follow a stated rule: verified
  only when every applicable test or case traced to the requirement passed (1.7).

**Working Draft 6** answers an external review of Working Draft 5 (20 findings). No
requirement of the specification changed; the tests did.

- **Outcomes.** **Fails if** is no longer a closed list: any departure from **Expected**
  fails a test (1.1, 1.2). A test that needs an operation Appendix C specifies and the
  implementation lacks now fails instead of passing (13.1). A test of an optional
  feature the implementation does not offer is `NOT_APPLICABLE`, not `PASS`.
- **Isolation.** Every test runs in a Project and a harness session of its own (1.6).
  States that tests used to take over from other tests are built as named postcondition
  fixtures (2.7), and the harness is checked before a run (2.8).
- **Fixtures.** `J-CATCH` fails both `Goodbye.` and `Bye now.`, as CT-SCT-008 requires.
  CT-CFG-016 uses `cts-len` instead of an undefined Validator.
- **Tests revised.** CT-ASM-009, CT-ASM-014, CT-ASM-016, CT-ASM-018, CT-ASM-019,
  CT-DEC-012, CT-DEC-013, CT-DEC-014, CT-DEC-018, CT-REL-018, CT-REL-032, CT-REL-036,
  CT-API-001, CT-API-002, CT-HRV-002, CT-MJG-006, CT-PLG-003, CT-PLG-005, CT-SDK-001,
  CT-SDK-002; and the fixtures of the tests that took over another test's state.
- **Tests added.** CT-CFG-025, one case per required configuration field of Appendix A,
  so that no row of Section 90 is left as Field. Each case has an identifier and an
  outcome of its own, and Section 90 traces each row to its case (1.2, Cases).
- **Test reports** list every requirement whose tests did not run (1.7).

