# CIR-03-EXP-001 — Controlled Comparison Protocol

**Version:** 0.2.0-draft  
**Status:** Review draft; not frozen  
**Claim:** CIR-03-C001 remains `proposed`  
**Measurement:** Not started

## 1. Question and claim boundary

Version 0.1’s V/O contrast holds observation coverage fixed within each matched case and therefore estimates an origin effect only. It does not estimate a separate observation-certainty effect. Version 0.2 proposes, but does not freeze, a factorial extension if both factors remain in scope: V (no origin, no certainty metadata), O (origin only), C (certainty only), and OC (both). Compare V/O and C/OC at matched certainty for origin effects; compare V/C and O/OC at matched origin for certainty effects. The current upstream path cannot execute all four conditions, and no experiment has run. The primary estimand, multiplicity rule, and interaction analysis remain unfrozen pending oracle and corpus review.

This does not test provenance in general and does not establish that the full Forms–Engine–Relay path is integrated. The pinned Forms and Engine artifacts demonstrate relevant component mechanisms; existing Rust/Go conformance vectors demonstrate agreement on declared vectors, not end-to-end decision accuracy.

## 2. Pinned implementation basis

| Component | Starting pin | Intended role |
|---|---|---|
| `cic-primitive-forms` | `3656153ca44cfeb902a5b3b73a6104e7ba325efe` | Normalize values and preserve authored/default/derived origin |
| Actual Engine used by Forms L2 CI (Go) | `109d3e2b57b7b21bef3c5e29e2f2335e422b9860` | Evaluator built by the pinned L2 workflow |
| Separately reviewed Engine Rust source | `91c412d30fd4d510bcf0c9550125fcb84013f840` | Source review only; not the executable used by the cited Forms L2 CI |
| Forms supported subset | blob `7ae38aec809099b7a512c3061aeb9abddf637550` | Implemented subset boundary |
| Engine `plan.rs` | blob `a3934e5188424637b2298f59d48102c2873790e1` | Object-level evaluation |
| Engine `conformance.rs` | blob `d4bb24eb24a06a49098bc0f66f59123e4e9f018e` | Field comparison and coverage |
| Engine `materialized.rs` | blob `d8618a72f1536ff3fc1d6a34eec836ab385d3f0f` | Materialized provenance/coverage model |

The Forms L2 workflow at commit `3656153ca44cfeb902a5b3b73a6104e7ba325efe` reads `testdata/p5/l2-engine-pin.txt` and builds the Go evaluator from Engine `109d3e2b57b7b21bef3c5e29e2f2335e422b9860`. The `91c412d...` Rust files listed below are not what that L2 job executes. At the tested bridge, Forms' keyed materialization contains origin but `intentOf(m)` forwards only values; the Engine protocol adapter reconstructs every intent as Authored. The proposed O condition is therefore unavailable on the current upstream L2 contract. No surrogate V/O logic or outcome was introduced. A reviewed upstream interface change and source-defined origin-sensitive oracle are prerequisites; until then, an L2 V/O trial is blocked, not merely unrun.

## 3. Conditions

Use matched cases with the same task, values, schema, and observation data. The available protocol v0.1 contrast (V versus O) holds coverage information fixed and therefore estimates an origin effect only.

The proposed factorial conditions are:

| Condition | Origin metadata | Observation-certainty metadata |
|---|---|---|
| V | withheld | withheld |
| O | supplied | withheld |
| C | withheld | supplied |
| OC | supplied | supplied |

Certainty metadata must be defined independently of value origin and must have a pinned upstream representation. The same case, values, schema, and source-defined policy are used across all applicable conditions. Compare V/O and C/OC for origin effects at fixed certainty; compare V/C and O/OC for certainty effects at fixed origin. Do not treat `Observed`, `Absent`, `Unobserved`, and `Unknown` as interchangeable values; their source-defined semantics must be adjudicated separately.

An origin or certainty field that is merely stored but does not reach and affect the decision path does not count as an implemented factor. The existing L2 integration gate remains blocking. No surrogate logic may stand in for the missing upstream path.

### Integration readiness gate

Before a confirmatory run, demonstrate the Forms input/output, the origin field’s path into the Engine decision, an invocation interface shared by V and O, and identical vector use in Rust and Go. If that path cannot be demonstrated, stop or propose a separately reviewed component-only synthetic study; do not infer end-to-end behavior.

## 4. Ground truth and cases

Freeze each case and its expected action before either condition is run. Two adjudicators record the pinned source rule, task, expected `ACCEPT`, `REJECT`, `NOT_COMPARABLE`, or `MUST_ABSTAIN` action, and rationale. Resolve disagreements through a third blinded adjudicator. Preserve original labels and decisions. If the source does not determine an outcome, retain the case as `UNVERIFIABLE`, not `MUST_ABSTAIN` (which is an affirmative oracle action).

Required case families:

| Family | Paired contrast | Purpose |
|---|---|---|
| Origin matters | Equal value, authored vs schema default | Test origin-sensitive decision |
| Origin matters | Equal value, authored vs derived, where source supports it | Test distinct provenance |
| Origin irrelevant | Only origin metadata changes | Negative control: decision should remain equal |
| Coverage | `Observed` vs `Absent` | Distinguish observed value from explicit absence |
| Coverage | `Observed` vs `Unobserved` | Prevent treating unobserved as absent |
| Coverage | `Unknown` vs known state | Test abstention / non-comparability |
| Invalid evidence | Malformed shape or unsupported combination | Require refusal or preregistered abstention |
| Schema change | Same authored input, different pinned default/schema | Separate origin from schema-version effects |

Exact corpus size and source frame are not set in this draft; they must be fixed before outcomes and before any result-guided case changes.

## 5. Outcomes, primary criterion, and denominators

For each registered case, preserve exactly one eligibility label: `ADJUDICABLE`, `UNVERIFIABLE`, or predeclared `OUT_OF_SCOPE`. Each condition emits one action (`ACCEPT`, `REJECT`, `NOT_COMPARABLE`, or `ABSTAIN`) or one execution state (`INVALID_OR_ERROR`, `NO_OUTPUT`). The ground-truth action `MUST_ABSTAIN` is matched only by output `ABSTAIN`. Thus a correct abstention is correct on a `MUST_ABSTAIN` case; abstaining on an `ACCEPT`, `REJECT`, or `NOT_COMPARABLE` case is not an exact match.

### Primary endpoint and decision rule

The primary endpoint is the paired difference `accuracy_O − accuracy_V` in exact-oracle action match on the preregistered, origin-sensitive `ADJUDICABLE` cases. The denominator is all such cases; `ABSTAIN` on a decision-required case, `INVALID_OR_ERROR`, and `NO_OUTPUT` are not exact matches. On `MUST_ABSTAIN` cases, `ABSTAIN` is an exact match.

An origin-aware result supports the preregistered finite-corpus claim only if: (1) the primary paired difference is greater than zero; (2) decision coverage in O is not lower than V on decision-required cases (zero non-inferiority margin); (3) neither the false-acceptance rate nor the false-rejection rate increases in O relative to V on their respective ground-truth strata; and (4) O leaves origin-insensitive negative controls unchanged. An increase in either error class fails the success criterion, even if exact-action accuracy improves; this makes the error-class guard consistent with the falsification rule below. If a required denominator is zero, report that comparison as `N/A` and do not claim that error class was shown not to increase. If integration or evidence gates fail, report `INCONCLUSIVE`. This is a finite-corpus decision rule, not a population-wide significance claim.

### Required metrics

Let `N` be all adjudicable cases; `N_sensitive` the origin-sensitive adjudicable cases; `N_decision` the cases whose expected action is not `MUST_ABSTAIN`; `N_abstain` the `MUST_ABSTAIN` cases. Report counts and denominators:

- exact-action accuracy: exact expected action / `N`, and separately on `N_sensitive`;
- primary paired difference: exact-action accuracy O minus V on the same `N_sensitive` pairs;
- decision coverage: valid non-`ABSTAIN` actions / `N_decision`; report O and V separately;
- correct abstention: `ABSTAIN` / `N_abstain`; report O and V separately;
- abstention rate and invalid/error/no-output rate, each over its applicable adjudicable denominator;
- false acceptance: incorrect `ACCEPT` / all ground-truth `REJECT` cases;
- false rejection: incorrect `REJECT` / all ground-truth `ACCEPT` cases;
- paired V/O disagreement / pairs with valid outputs in both conditions;
- origin-insensitive negative-control change rate / evaluable negative-control pairs;
- Rust–Go disagreement / identical vectors evaluated by both implementations.

Also report `UNVERIFIABLE`, `OUT_OF_SCOPE`, failures, and missing outputs; never drop them from the report. A zero denominator is `N/A`, not zero. Keep exact-action correctness separate from decision coverage and correct abstention; do not score a correct required abstention as an error.
## 6. Blinding, controls, and falsification

Freeze labels and case order, then run conditions under anonymized IDs. Adjudicators remain blind to condition and implementation labels until ground truth is locked. Record unblinding and any adjudication changes with original value and rationale.

Required controls include origin-insensitive pairs, distinct coverage states, malformed inputs, a pinned schema/default change, and separate Rust/Go runs on the same vectors.

The claimed decision benefit is unsupported if O does not improve the preregistered primary error measure, introduces offsetting false-acceptance/rejection errors, changes origin-insensitive controls, or reduces selective error only by abstaining more. A result dominated by unverifiable cases, missing outputs, language disagreement, or an unproven integration path is **inconclusive**, not a win or falsification.

## 7. Freeze and limitations

The primary endpoint and success rule in v0.1 apply only to the origin contrast at fixed coverage. A factorial extension cannot inherit them as a joint origin-and-certainty claim. Before measurement, a reviewed version must choose its primary estimand(s), multiplicity handling, and whether an interaction is confirmatory or descriptive. Error classes and abstention remain separately reported; do not introduce a scalar loss score unless weights are justified independently and frozen before outcomes.

Before measurement, freeze the corpus, source pins/digests, ground truth, conditions, baseline rules, exclusions, seed/order, metrics, and executable commands. Post-freeze changes require a new version and preserve the old protocol and outputs.

Open items: exact sample size/source frame; baseline missing/null rules; executable V/O decision path; proof that origin reaches the Engine decision; and feasibility thresholds. This draft supports protocol review only. No empirical tests ran, no claim or repository state changed, and `CIR-03-C001` remains `proposed`.
