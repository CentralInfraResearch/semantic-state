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
