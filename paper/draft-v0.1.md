# CIR-03 — Provenance-Preserving Semantic State

**Working manuscript v0.6 · 2026-12-13**

**Claim:** CIR-03-C001, proposed. **Comparative V/O results:** none; source audit found the current L2 path drops origin before Engine evaluation. **Not peer reviewed.**

## Abstract

This proposal asks whether preserving value origin and observation certainty improves semantic decisions over value-only comparison. It treats provenance and certainty as potentially decision-relevant information and proposes tests across FULL and DELTA observations, language implementations, negative controls, and decision errors. No comparative results are available in the current research record, so this draft states a testable design rather than a conclusion.

## Research question

Does preserving value origin and observation certainty improve semantic decisions over value-only comparison?

The intended comparison is between a value-only interpretation and one that retains origin metadata and observation certainty. The outcome of interest is correctness of a declared semantic decision under preregistered ground truth, including cases where absence, unknown, partial observation, and explicit values differ.

## Proposed method

The repository proposes checks for:
- cross-language equivalence;
- FULL versus DELTA semantics;
- negative controls;
- decision errors.

A reviewable protocol still needs to define a versioned fixture corpus, the decision task and ground truth, how incomplete observations are represented, the primary error metrics, and how adjudicators remain blind to implementation labels. RFC 6243, RFC 8342, and YANG NMDA are prior-art search seeds only; their relevance and coverage have not been reviewed in this draft.

## Evidence available

CIR-03-C001 remains proposed; its evidence and review references are empty. No empirical comparison, frozen test corpus, or independent scientific review is recorded here. Passing repository CI would establish only the stated software checks, not the research claim.

## Limitations and next work

“Improvement” must be operationalized before results are collected. A representation can preserve more metadata without improving decisions, and can add complexity or new error modes. The next step is a preregistered protocol with explicit counterexamples and a baseline value-only decision procedure.


## Source-survey addendum (v0.2 · 2026-12-13)

### Existing CIC implementation and conformance evidence

The [cic-primitive-forms README at commit 3656153](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/README.md) describes independent Rust and Go implementations over a shared conformance corpus. It reports normalization/denormalization that retains the origin of values, and pinned reference vectors for policy behavior. This is existing implementation and conformance evidence relevant to the proposed question. It does not by itself show that preserving origin improves decision accuracy against an independently specified ground truth.

The [cic-primitive-engine README at commit 91c412d](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/README.md) documents a separate materialized-object and conformance layer, including Rust/Go differential vectors and explicit boundaries around what a successful verdict establishes. Its own status is described as early and its API as unstable. The local cic-observe-core revision inspected during this survey is not retrievable from its public remote at that SHA; it is therefore excluded from the reproducible source inventory until an immutable public revision is identified.

### Initial related work (not a systematic review)

[RFC 8342, Network Management Datastore Architecture](https://www.rfc-editor.org/rfc/rfc8342), defines origin metadata for operational data, including intended, dynamic, system, learned, default, and unknown origins. This is direct prior art for representing data origin. The CIR-03 question must therefore be narrower than whether origin metadata is useful in general: it concerns whether the specific combination of origin and observation-certainty semantics changes decision outcomes relative to an explicit value-only baseline under controlled cases.

This initial comparison is not a novelty assessment. A versioned corpus, decision ground truth, metrics, and broader review of provenance and partial-observation literature remain necessary before measurement.


## v0.3 — Implementation-level mechanism analysis

### Forms: syntax, schema, and origin-preserving normalization

At pinned Forms revision `3656153ca44cfeb902a5b3b73a6104e7ba325efe`, Rust and Go implementations share a conformance corpus. The library parses/emits primitive documents, validates against a pinned schema, and converts short and expanded representations. Its normalization path resolves schema defaults while retaining value origin; denormalization can therefore distinguish authored values from injected defaults rather than returning only the final scalar. Policy resolution is represented as data describing effective access and modification rules for each position. The [pinned project contract](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/README.md), [normalization implementation](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/normalizewithpolicy.go), and shared [conformance corpus](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe/corpus) make the behavior inspectable.

This mechanism preserves **where a value came from** and computes policy surfaces. It does not itself decide whether an observed infrastructure state should be accepted, whether an actor is authorized, or whether an action should execute. Those are downstream decisions and must not be attributed to normalization.

### Engine: materialized object and conformance verdict

At pinned Engine revision `91c412d30fd4d510bcf0c9550125fcb84013f840`, the Engine operates on a closed materialized object rather than reinterpreting authored YAML. Its implementation separates field comparison/classification, collection topology and element identity, whole-object evaluation, and digest projections. Rust and Go peers are checked against shared differential vectors. See the [pinned Engine contract](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/README.md), [conformance evaluator](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/conformance.rs), [collection identity logic](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/collection.rs), and [differential corpus](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840/conformance/differential).

A useful abstract pipeline is:

`authored document → Forms parse/validate/normalize (with origin) → materialized object → Engine field/collection comparison → conformance or drift evidence`.

The digest projection commits to selected canonical representations; it does not turn a verdict into proof of observation truth. The Engine is described as early, and the available differential corpus establishes cross-language agreement on its declared vectors, not decision accuracy against an independent operational ground truth.

The current conformance corpus supplies candidate mechanics and negative controls; it does not by itself establish the benefit or correctness of a decision policy. CIR-03-C001 remains proposed.



### Research implication

The testable question is narrower than whether provenance is generally useful: under controlled cases, does retaining origin and certainty change a downstream decision relative to value-only comparison, and are those changes correct against predeclared ground truth? Tests should include authored versus defaulted equality, missing versus unknown observations, list identity/reordering, malformed or duplicate keys, and cross-language agreement. The current conformance corpus supplies candidate mechanics and negative controls; it does not by itself establish the benefit or correctness of a decision policy. CIR-03-C001 remains proposed.


## v0.4 — Worked cases, implementation evidence, and prior art

### Why equal values may not mean equal state

Suppose two materialized configurations both contain replicas = 3. In one, a user explicitly authored the value; in the other, it was supplied by a schema default. A value-only comparator sees equality. An origin-aware representation can preserve the distinction for a later policy or audit question without claiming that the current numeric values differ. The distinction matters only if a predeclared downstream decision uses it; metadata preservation alone is not an accuracy improvement.

A second example separates absence from uncertainty. If a partial observation omits a field because the observer did not query it, that is not equivalent to observing that the field is absent. Treating both as null can turn “not known” into “known not present.” These examples motivate a factorial test design: authored/defaulted, explicit/missing, known/unknown, and reordered/stable-identity collections. They are proposed test cases, not reported decision outcomes.

### The implemented path and what its tests establish

At the pinned Forms revision, parsing, schema-bound validation, short/expanded conversion, normalization, and denormalization are shared across Rust and Go through a common conformance corpus. The normalization path retains value origin while applying schema defaults. The separate Engine consumes a materialized object, compares fields and collections, evaluates conformance, and produces selected digest projections; it does not reinterpret authored input or decide authorization.

This separation suggests a falsifiable pipeline:

authored representation → parse and schema check → normalize with origin → materialized state → field/collection comparison → conformance or drift record.

The shared corpus can reveal cross-language disagreements on defined vectors. It cannot show that the vectors cover the relevant state space, or that a conformance result agrees with independently established operational truth. A differential test is evidence of implementation agreement, not evidence that the agreed semantics are correct.

### Prior art and the narrower research question

RFC 8342 already defines origin metadata for operational configuration, including intended, dynamic, system, learned, default, and unknown origins ([RFC 8342 §5.3.4](https://www.rfc-editor.org/rfc/rfc8342.html)). Database provenance research distinguishes where-provenance (source locations) from why-provenance (which source facts influenced an output); later work explicitly models uncertainty together with lineage ([Buneman, Khanna & Tan, ICDT 2001](https://doi.org/10.1007/3-540-44503-X_20); [Benjelloun, Das Sarma, Halevy et al., VLDB Journal 2008](https://doi.org/10.1007/s00778-007-0080-z)). These works establish substantial prior art for origin and lineage. They do not directly answer whether the particular combination of authored/defaulted origin and observation certainty changes the correctness of state decisions in the CIC Forms/Engine pipeline.

Accordingly, CIR-03 does not claim novelty for provenance or origin metadata in general. Its narrower contribution to test is the integration of value-origin and observation-certainty information through a concrete normalization/materialization/conformance path, and whether that information changes downstream decisions correctly against a preregistered ground truth compared with a value-only baseline. The existing implementation and shared cross-language vectors establish inspectable mechanics and agreement on those vectors; they do not establish decision improvement or semantic adequacy.

The empirical target must therefore be decision correctness against a preregistered ground truth, compared with an explicit value-only baseline. Report false acceptance, false drift, abstention/unknown handling, and cross-language disagreement separately. Include cases where the extra metadata should make no difference; otherwise the origin-aware method could appear better merely by changing more decisions.

### Evidence limits

The current pinned implementation and conformance artifacts support mechanism-level statements. The local cic-observe-core revision previously inspected is not available from its public remote at that SHA and remains excluded from the reproducible source inventory. No independent operational ground truth, blinded adjudication, corpus-wide decision accuracy, or claim-level scientific review is recorded. CIR-03-C001 remains proposed.

**References:** [Forms pinned source and corpus](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe); [Engine pinned source and differential corpus](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840); [RFC 8342](https://www.rfc-editor.org/rfc/rfc8342.html); [Buneman et al. 2001](https://doi.org/10.1007/3-540-44503-X_20); [Benjelloun et al. 2008](https://doi.org/10.1007/s00778-007-0080-z).

## v0.5 revision note

Corrected the ICDT 2001 DOI in the reference list and made the contribution boundary explicit. The v0.5 description of a pinned Forms/Engine comparison stated the intended research question, not a demonstrated origin-carrying L2 path. The v0.6 source audit below narrows the current implementation claim; no empirical result or claim-status change is introduced.



### Source-level L2 integration finding (v0.6)

A source audit of the pinned Forms L2 path found a concrete integration boundary. Forms commit `3656153ca44cfeb902a5b3b73a6104e7ba325efe` [materializes keyed fields](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/materialize_keyed.go) with `authored` or `schema_default` provenance and includes that field in its materialized projection. The [L2 test](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/l2_engine_test.go)'s `intentOf(m)` then forwards only field values to the Engine; provenance, capability, and the Forms projection digest do not enter the protocol-2 intent map.

The actual Engine revision used by that CI is `109d3e2b57b7b21bef3c5e29e2f2335e422b9860`, as recorded by the Forms L2 pin file and workflow. At that pin, the [protocol-2 request type](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/v2.go) carries a values map; the [adapter](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/evalcli.go) constructs each incoming intent as `Authored`, and the [plan](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/plan/plan_v2.go) resolves field values for comparison. The separately cited Engine Rust revision `91c412d30fd4d510bcf0c9550125fcb84013f840` is a source-review pin, not the executable in the cited L2 run. The [existing L2 CI run](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543) passed its real evaluator and receipt checks, but it does not test an origin-aware decision.

**Result:** the current upstream L2 route is value-only at the decision boundary. An O condition cannot be run through that route without changing the upstream interface or adding a local shim that supplies semantics absent from the source contract. This work did neither. At the separately reviewed Rust API, a source-derived origin-insensitive control candidate is available: hold value, coverage, and plan fixed, and vary intent evidence from `Authored(v)` to `SchemaDefault(v)`; `plan::evaluate` resolves the same value before comparison. This is a code-derived expected equivalence, not an executed test or L2 result. The current pinned contracts do not specify an oracle action that must differ when only origin changes, so no origin-sensitive ground-truth case can be formed without inventing policy. No V/O measurement or accuracy result is claimed. The proposed experiment remains blocked at integration and origin-sensitive oracle availability.

## v0.6 revision note

Added the pinned Forms→Engine L2 source finding and corrected the distinction between the Engine revision actually executed by Forms CI and the separately reviewed Rust source pin. No V/O trial or claim promotion occurred.
