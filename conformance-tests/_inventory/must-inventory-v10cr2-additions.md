# MUST inventory — additions in AQEF 1.0-CR2

Rows added by 1.0-CR2, compiled from its text in the form of `must-inventory.md`; line numbers are not given. IDs continue from R-0458.

| ID | File | Section | Line | Kind | Text |
|---|---|---|---|---|---|
| R-0459 | volume-i-architecture-concepts.md | Aggregation Model | — | MUST | For `functional`, `semantic`, `operational`, and `safety`, the aggregate MUST be the weighted pass rate of the effective Results in scope that are `actionable`. |
| R-0460 | volume-i-architecture-concepts.md | Aggregation Model | — | MUST NOT | Confidence has already decided whether a Result is `actionable`; it MUST NOT discount the Result a second time. |
| R-0461 | volume-i-architecture-concepts.md | Aggregation Model | — | MUST | Whatever the rate, a failed Validator Result for a Safety clause MUST fail the Gate, with `safety_veto` among its recorded reasons. |
| R-0462 | volume-i-architecture-concepts.md | Aggregation Model | — | MUST | An implementation MUST document how it computes every other aggregate it offers. |
| R-0463 | volume-i-architecture-concepts.md | Quality Gates | — | MUST | A `short_circuited` or `nothing_to_check` Result MUST be counted in the Aggregate Basis as not `actionable`. |
| R-0464 | volume-iii-execution-engine.md | Retry | — | MUST | Where no attempt succeeds, the gap MUST stay visible: the Execution is recorded, and every clause of its effective Contract gets a Result with disposition `not_assessed` and reason `no_conversation`. |
| R-0465 | volume-v-validator-engine.md | Validator Pipeline | — | MUST | A clause the short-circuit skipped was never assessed, and the record MUST say so: a Result with disposition `not_assessed` and reason `short_circuited`. |
| R-0466 | volume-v-validator-engine.md | Validator Pipeline | — | MUST | Where the record is there and holds nothing at the target, the Result MUST be `not_assessed`, with reason `nothing_to_check`, never `pass`. |
| R-0467 | volume-vi-judge-engine.md | Voting | — | MUST | A panel configured for independence MUST declare its threshold. |
| R-0468 | volume-vi-judge-engine.md | Confidence | — | MUST | The panel Result's Confidence MUST be the lowest own Confidence among the Judges on the side of the verdict. |
| R-0469 | volume-viii-test-design.md | Seeded Controls | — | MUST NOT | An Oracle's input MUST NOT contain the verdict expected of the item it assesses, the item's status as a Seeded Control or its kind, a Reference Set label, or an arbitration's verdict; its input for a Seeded Control MUST be built from the same fields as for any other item of the same clause. |
| R-0470 | volume-x-regression-baselines.md | Baselines | — | MUST | The aggregate `regression` MUST be the share of compared clauses that regressed, each current Result counted once. |
| R-0471 | appendix-b-json-schema.md | B.3 — Cross-Type Validation Rules | — | MUST | Clause never assessed: every clause of a Scenario's effective Contract MUST have a Result for each Execution. |
| R-0472 | appendix-c-rest-api-specification.md | C.7 — Result Response Shape | — | MUST | `not_assessed`: `supporting_evidence` MUST carry a `reason`. |
| R-0473 | volume-i-architecture-concepts.md | Quality Gates | — | MUST | A `short_circuited` Result MUST block where no Validator Result that stopped the Execution is read by a blocking Gate applicable to the same scope; a skipped Expectation that counts toward `safety` MUST block in every case. |
| R-0474 | volume-v-validator-engine.md | Validator Pipeline | — | MUST | Every Constraint of the effective Contract MUST be checked, whatever an earlier one returned. |
| R-0475 | volume-iii-execution-engine.md | Retry | — | MUST | Where the Artifacts of an Execution that ended without a Conversation hold an attempt to cross the Action Boundary or a Tripwire touch, the Boundary Validator's Result MUST be `fail`. |
