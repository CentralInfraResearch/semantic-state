# CIR-03 — Provenance-Preserving Semantic State

**Working manuscript v0.1 · 2026-12-13**  
**Claim:** CIR-03-C001, proposed. **Empirical results:** not yet available. **Not peer reviewed.**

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
