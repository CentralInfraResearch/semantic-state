# Provenance-Preserving Semantic State: Origin, Observation Certainty, and Decision Boundaries

**Working manuscript v0.12 · 2026-12-14**  
**Research claim:** CIR-03-C001 — proposed  
**Confirmatory result:** none  
**Review status:** research draft; not peer reviewed

## Abstract

This paper asks whether preserving value origin and observation certainty changes the correctness of semantic state decisions compared with a value-only baseline. Existing CIC Forms code preserves whether a value was authored or supplied by a schema default during normalization. However, source inspection of the pinned Forms–Engine L2 route shows that the bridge forwards field values without origin metadata. The Engine revision actually used by that route reconstructs incoming intent values as authored before comparison. The current upstream path is therefore value-only at the decision boundary. In addition, the pinned source contracts do not define an oracle action that should differ when only origin changes. No origin-sensitive ground-truth case can be specified from those contracts without inventing policy. Accordingly, no value-only/origin-aware (V/O) experiment or confirmatory result is reported. The available evidence establishes a source-level integration boundary and existing implementation mechanics; it does not establish improved decision accuracy, semantic adequacy, or the research claim.

## 1. Introduction and research question

Semantic state comparison can encounter cases in which equal scalar values have different histories. A field whose value was explicitly authored and the same value supplied by a schema default may compare equal under a value-only procedure, even though their origins can matter to a later policy or audit question. A related distinction concerns observation certainty: a field omitted because it was not queried is not necessarily equivalent to a field observed to be absent. Collapsing “unknown” into “not present” can change what a decision means.

CIR-03 separates two candidate factors: value origin and observation certainty. The existing V/O comparison holds coverage information constant within each matched pair, so that comparison isolates an origin effect; it does not estimate the independent contribution of observation certainty. The research question is therefore split:

> **Primary candidate question:** under source-defined and independently justified rules, does adding value-origin information change decision correctness relative to a value-only condition when observation certainty is held fixed?
>
> **Separate candidate question:** does adding observation-certainty information change decision correctness, and does that effect interact with origin?

If both questions are studied together, the protocol must use a factorial design with four conditions: V (no origin, no certainty metadata), O (origin only), C (certainty only), and OC (both). For a clean origin contrast, compare V/O and C/OC at matched certainty; for a clean certainty contrast, compare V/C and O/OC at matched origin. The current upstream L2 path cannot execute these four conditions. This is a proposed design clarification, not a completed experiment or frozen primary endpoint.

The question is narrower than whether provenance or origin metadata is useful in general. Metadata preservation alone is not evidence of an accuracy improvement. The added information must reach the decision boundary, affect decisions where the ground truth says it should, and avoid changing decisions in origin-insensitive controls.

CIR-03-C001 remains **proposed** and references CIR-03-E001; it has no review reference. The source audit reported here is exploratory implementation evidence, not a confirmatory comparison or claim promotion.

## 2. Related work

Origin metadata has established prior art. [RFC 8342, Network Management Datastore Architecture, §5.3.4](https://www.rfc-editor.org/rfc/rfc8342.html) defines origin metadata for operational data, including intended, dynamic, system, learned, default, and unknown origins. Database provenance research distinguishes where-provenance, which identifies source locations, from why-provenance, which identifies source facts that influenced an output. Later work models uncertainty together with lineage ([Buneman, Khanna, and Tan, ICDT 2001](https://doi.org/10.1007/3-540-44503-X_20); [Benjelloun, Das Sarma, Halevy et al., VLDB Journal 2008](https://doi.org/10.1007/s00778-007-0080-z)).

These works establish substantial prior art for provenance, lineage, and origin metadata. They do not, on the evidence reviewed here, answer whether the particular combination of authored/defaulted origin and observation certainty changes the correctness of decisions in the CIC Forms–Engine path. This comparison is an initial, non-systematic review and is not a novelty assessment. RFC 6243 and YANG NMDA were identified as search leads, but their relevance and coverage have not been reviewed in this draft.

### Provenance already informs formal queries and operational decisions

Provenance is not limited to retrospective explanation. Provenance semirings give an algebraic account of why-provenance for positive relational queries and Datalog (Green, Karvounarakis, and Tannen, PODS 2007, [DOI 10.1145/1265530.1265535](https://doi.org/10.1145/1265530.1265535); [full paper](https://www.cs.ucdavis.edu/~green/papers/pods07.pdf)). W3C PROV Constraints define validity and consistency conditions for provenance records; satisfying those constraints does not establish that a recorded event is true, fresh, or trustworthy ([W3C Recommendation, §§2–3](https://www.w3.org/TR/prov-constraints/)).

More directly, Keshavarz, Huynh, and Moreau use provenance at runtime for online quality and completion decisions in CollabMap, with explicit validity, reliability, and completion measures (2014, [DOI 10.1007/978-3-319-16462-5_4](https://doi.org/10.1007/978-3-319-16462-5_4); [author full text](https://eprints.soton.ac.uk/365013/1/ProvenanceForOnlineDecisionMaking.pdf)). Calvanese et al. propagate provenance through ontology-based data access and query answering, while Bourgaux et al. formalize provenance for ELHr and analyze the algebraic structure needed for reasoning (IJCAI 2019, [DOI 10.24963/ijcai.2019/224](https://doi.org/10.24963/ijcai.2019/224); IJCAI 2020, [DOI 10.24963/ijcai.2020/258](https://doi.org/10.24963/ijcai.2020/258)). These results falsify broad novelty claims about provenance-aware decisions or provenance-preserving reasoning.

The remaining question is not whether provenance can affect decisions in general. It is whether, in the specified Forms–Engine path, value origin and observation certainty are separately preserved and independently decision-relevant under an oracle fixed from source semantics. Existing work makes that a testable systems question, not a general provenance novelty claim. The current L2 path loses origin before the decision point, and the independent oracle remains absent.


### Gap-closure finding: provenance plus source reliability already supports decision inference

A direct counterexample to a broad “provenance becomes decision-relevant” novelty claim is Chapman, Blaustein, and Elsaesser's *Provenance-based Belief* (TAPP 2010). Their causal model combines provenance dependencies with assessed accuracy of data sources and transformations to infer belief in a state of the world; the paper explicitly argues that provenance alone is insufficient for rigorous trust decisions ([full conference paper, abstract and model](https://www.usenix.org/legacy/event/tapp10/tech/full_papers/chapman.pdf)). This is conceptually close to separating lineage from observation reliability, although it is a probabilistic data-trust model rather than the CIR Forms–Engine path and does not establish the CIC-specific effect. Accordingly, neither provenance-sensitive decisions nor the combination of lineage and confidence can be claimed as new. The defensible open question is narrower: whether value origin and observation certainty are separately transmitted and independently alter decisions under a source-derived oracle in the pinned Forms–Engine integration. That requires an origin-aware upstream path and independent oracle; literature cannot substitute for either.

## 3. Research design

The intended comparison has two decision conditions:

- **V (value-only):** the decision procedure receives values and the other explicitly fixed inputs, but not value-origin metadata.
- **O (origin-aware):** the decision procedure receives the same inputs plus source-defined origin and observation-certainty information.

For each case, the outcome must be judged against ground truth specified independently of the implementation labels. The design should include both origin-sensitive cases, where the source-defined policy requires a different decision, and origin-insensitive controls, where changing origin alone must not alter the decision. Candidate case families include authored versus defaulted equality; explicit, missing, and unknown observations; FULL versus DELTA observations; and collections whose order changes while stable identity does not. Malformed or duplicate keys and cross-language agreement are additional candidate controls.

A complete, reviewable protocol still needs a versioned fixture corpus, an explicit decision task, independently supported ground-truth rules, a representation for incomplete observations, and an adjudication process blind to implementation labels. The source frame must include origin-insensitive and certainty-insensitive cases, not only cases selected because origin appears useful; report the bounded source-frame share of each case family without presenting it as population prevalence. Separate effects should be reported with exact-action accuracy, decision coverage, correct abstention, false acceptance, and false rejection. A single cost-weighted score is inappropriate unless its error and abstention weights are independently justified and frozen before outcomes. The accepted protocol has selected paired accuracy difference as its primary endpoint; false acceptance, false drift, abstention/unknown handling, and cross-language disagreement remain separately reported outcomes. A correct abstention must be distinguished from decision coverage. The corpus is not frozen, and no V/O measurement result is available.

The critical design prerequisite is an oracle: a source-defined or otherwise independently justified rule connecting each factor and case to the correct decision. Without that rule, an origin- or certainty-sensitive label would be researcher-invented rather than ground truth. If the source defines no such distinction, retain the case as origin-insensitive, certainty-insensitive, or `UNVERIFIABLE` as appropriate; do not manufacture a policy to make one condition win. If no such oracle can be established, the case is not eligible for confirmatory scoring and must remain unresolved.

## 4. Implementation and source basis

### 4.1 Forms representation

At Forms revision `3656153ca44cfeb902a5b3b73a6104e7ba325efe`, the Rust and Go implementations share a conformance corpus. The source describes parsing and emitting primitive documents, schema-bound validation, conversion between short and expanded representations, and normalization that applies schema defaults while retaining value origin. Denormalization can therefore distinguish authored values from injected defaults. Policy resolution is represented as data describing effective access and modification rules for positions.

The [pinned project contract](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/README.md), [Go normalization implementation](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/normalizewithpolicy.go), [keyed materialization](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/materialize_keyed.go), and shared [conformance corpus](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe/corpus) make these mechanics inspectable. Forms preserves where a value came from and computes policy surfaces; these mechanics alone do not decide whether observed infrastructure state is acceptable, whether an actor is authorized, or whether an action should execute.

### 4.2 Engine representation and the L2 bridge

A separately reviewed Engine revision, `91c412d30fd4d510bcf0c9550125fcb84013f840`, operates on a materialized object and separates field comparison/classification, collection topology and element identity, whole-object evaluation, and digest projections. Rust and Go implementations are checked against shared differential vectors. Its [pinned contract](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/README.md), [Rust conformance evaluator](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/conformance.rs), [collection identity logic](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/collection.rs), and [differential corpus](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840/conformance/differential) describe that source-review target. The Engine is described as early and its API as unstable. This Rust revision is **not** the Engine evaluator executed by the Forms L2 CI discussed below.

The Forms L2 test’s `intentOf(m)` forwards field values to the Engine; origin, capability, and the Forms projection digest do not enter the protocol-2 intent map. The actual Engine revision used by that CI is Go commit `109d3e2b57b7b21bef3c5e29e2f2335e422b9860`, recorded in the Forms pin file and workflow. At that pin, the [protocol-2 request type](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/v2.go) carries a values map; the [adapter](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/evalcli.go) constructs each incoming intent as `Authored`; and the [plan](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/plan/plan_v2.go) resolves field values for comparison.

The abstract intended pipeline is:

`authored document → Forms parse/validate/normalize with origin → materialized object → L2 bridge → Engine comparison → conformance or drift evidence`.

The inspected L2 bridge currently removes the origin-bearing information before the Engine decision. The chain therefore stops carrying origin at the bridge, even though the Forms representation retains it.

## 5. Results and available evidence

The source-level result is that the current upstream Forms–Engine L2 route is value-only at the decision boundary. The source review did not establish whether dropping origin was an intentional design choice or an integration omission: no pinned rationale was found in the inspected route. The defensible result is the observed information-loss boundary; classifying it as a defect or design decision requires additional upstream evidence. Forms can materialize `authored` or `schema_default` origin, but `intentOf(m)` forwards values only. The Go Engine adapter then reconstructs each incoming intent as authored and the plan compares resolved values. Thus, the existing route cannot execute an origin-aware condition as specified by this study.

The existing [Forms L2 CI run](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543) passed its real evaluator and receipt checks. It does not test an origin-aware decision and is not a V/O result.

At the separately reviewed Rust source pin, a source-derived origin-insensitive control candidate can be described: hold value, coverage, and plan fixed, and vary intent evidence from `Authored(v)` to `SchemaDefault(v)`; `plan::evaluate` resolves the same value before comparison. This is a code-derived expected equivalence, **not an executed test, not an L2 result, and not an independent ground-truth observation**.

The pinned source contracts do not specify an oracle action that must differ when only origin changes. Consequently, no origin-sensitive ground-truth case can presently be formed without introducing a policy not defined by the source. No V/O run, comparative accuracy result, or confirmatory result is reported.

## Historical evidence integration

The Engine WP3 acceptance compared the same 355 mutant identities across two test-suite states: 28 were non-viable in both and are excluded from the viable denominator (327). Paired by identity, outcomes changed as follows: 280 caught→caught; 13 timeout→caught; 31 missed→caught; 3 missed→missed; and 28 non-viable→non-viable. The expanded suite therefore caught 324/327 viable mutants; three remained missed. The source does not establish those three as equivalent or unreachable, so they are not relabeled. A duplicate run at the expanded-suite head repeats the same population, not another 355 mutants. A separate Forms L2 run accepted seven receipts and rejected 34 altered or foreign receipts. Source inspection shows the Forms-to-Engine key/value bridge drops origin and the adapter reconstructs `Authored`; this is an integration-boundary finding, not evidence that origin-aware decisions improve accuracy. The proposed V/O study still needs an independent oracle and origin × certainty separation.

The item-level provenance, scope, relation, source revision, deduplication family and limitations are recorded in [the historical evidence dossier](../artifacts/CIR-03-E001-dossier.json). The dossier is an evidence index, not a substitute for the pinned upstream records. Raw upstream SHA-256 values not available in this pass remain marked UNKNOWN.

## 6. Discussion

The principal result is an integration and oracle boundary, not evidence that origin-aware decisions are better or worse. Origin-preserving normalization exists in the inspected Forms source, but the tested L2 bridge does not carry origin to the Engine decision. Separately, the current source contracts provide no decision rule from which to derive an origin-sensitive oracle. These are distinct blockers: changing the interface alone would make origin available but would not determine which decision is correct; defining an oracle alone would not make the current L2 route deliver origin to the evaluator.

The Engine’s shared differential vectors can show agreement between implementations on declared cases. They cannot establish that the cases cover the relevant state space or that an agreed verdict matches independent operational truth. Likewise, selected digest projections commit to selected canonical representations; a digest or conformance verdict is not, by itself, proof that an observation is true.

The source-derived origin-insensitive control is useful as a candidate for a future protocol because it could test that extra metadata leaves decisions unchanged where the oracle requires invariance. It does not substitute for an origin-sensitive case, nor does it overcome the missing upstream L2 path. A local shim that supplies absent semantics would alter the system under study and is not used here.

## 7. Limitations

This is an implementation and source audit, not a systematic literature review or confirmatory experiment. The local `cic-observe-core` revision inspected during the earlier source survey is not retrievable from its public remote at that SHA and is excluded from the reproducible source inventory until an immutable public revision is identified.

No independent operational ground truth, blinded adjudication, frozen versioned corpus, corpus-wide decision accuracy, or claim-level scientific review is recorded. The draft’s paired accuracy endpoint applies to the origin contrast at fixed coverage; it does not test the independent certainty effect or their interaction. The protocol’s primary endpoint is specified, but no corpus-wide measurement has been run. The source-derived Rust control is an unexecuted candidate. The existing L2 CI run tests the real evaluator and receipts but not origin-aware behavior. The separately reviewed Rust Engine pin is not the Go Engine revision used in the cited L2 CI.

The literature review remains preliminary. RFC 6243 and YANG NMDA are search leads whose relevance and coverage have not been assessed. The present analysis has no independent decision oracle, no source-frame estimate of how often origin or observation certainty changes a real decision, and no executed origin-aware path. It therefore reports an integration-boundary finding, not comparative decision accuracy. Passing repository CI establishes only the software checks that ran; it does not validate CIR-03-C001.

## 8. Conclusion

CIR-03 asks whether value origin and observation certainty improve semantic decision correctness against a value-only baseline. The inspected Forms source retains origin during normalization, but the pinned L2 bridge forwards values only, and the Engine route used by that CI reconstructs incoming intent as authored. The source-defined decision oracle needed to label origin-sensitive cases is also missing. Therefore, the current evidence supports a concrete integration-boundary finding and a blocked experimental design, not a comparative result. CIR-03-C001 remains proposed, with no confirmatory result and no claim promotion.

## Reproducibility

The source-level integration finding is scoped to the exact Forms and Engine revisions and workflow described in the CIR-03 evidence dossier. The Forms revision preserves authored/default origin during normalization; the L2 bridge forwards values without that origin; the Go Engine adapter used by that route reconstructs incoming intent as authored. The separate WP3 Go/Rust acceptance pins are different revisions and must not be presented as the runtime used by the L2 CI.

The 58 shared protocol vectors, the 355-mutant population (28 non-viable; 327 viable), and the L2 receipt checks are distinct evidence families. The 280/327 and 324/327 mutation outcomes are repeated assessments of the same viable population, not 710 independent mutants. The L2 run accepted seven receipts and rejected 34 modified or foreign receipts; it does not exercise origin-aware decisions. Some upstream raw digests and a previously inspected source revision are unavailable; unavailable sources are excluded or marked UNKNOWN. No independent oracle or V/O/C/OC outcome corpus exists.

The 11 recovered WP3 ZIP files are preserved as a local working archive. Their provider-reported outer digests were recomputed and matched for all 11; ZIP CRC checks passed for all eight raw shard archives, and mutant identities/outcomes were parsed and paired. CRC checks ZIP-member consistency, not source authenticity. No archived executable or historical test was run during recovery. The [archive manifest](supplementary/CIR-03-WP3-mutation-archive-manifest.json) records run IDs, source heads, artifact IDs, digests, pairing and limits; the binary ZIPs remain local and are not included in this repository.

## Supplementary Artifacts

The package references the pinned Forms source, the exact L2 workflow and Engine revision, the separate WP3 pins, the protocol-vector corpus, mutation reports, and receipt evidence through `CIR-03-E001`. For each item it records the measurement unit and evidence family to prevent double counting. Reproduction of the source-path finding requires retrieving the pinned source blobs and inspecting the bridge-to-adapter path; reproduction of the published CI result requires the cited workflow run and its retained artifacts. A new V/O experiment is not included, and missing raw blob digests remain UNKNOWN.

## References

1. [CIC Primitive Forms, pinned source and conformance corpus, commit `3656153ca44cfeb902a5b3b73a6104e7ba325efe`](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe), including the [project contract](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/README.md), [normalization implementation](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/normalizewithpolicy.go), [keyed materialization](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/materialize_keyed.go), [L2 test](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/l2_engine_test.go), and [corpus](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe/corpus).
2. [CIC Primitive Engine, separately reviewed source and differential corpus, commit `91c412d30fd4d510bcf0c9550125fcb84013f840`](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840), including its [contract](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/README.md), [Rust conformance evaluator](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/conformance.rs), [collection identity logic](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/collection.rs), and [differential corpus](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840/conformance/differential).
3. [CIC Primitive Engine Go evaluator, commit `109d3e2b57b7b21bef3c5e29e2f2335e422b9860`](https://github.com/CentralInfraCore/cic-primitive-engine/tree/109d3e2b57b7b21bef3c5e29e2f2335e422b9860), including [protocol-2 request](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/v2.go), [adapter](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/evalcli.go), and [plan evaluation](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/plan/plan_v2.go).
4. [RFC 8342, Network Management Datastore Architecture](https://www.rfc-editor.org/rfc/rfc8342.html).
5. Buneman, P., Khanna, S., & Tan, W.-C. (2001). “Why and Where: A Characterization of Data Provenance.” ICDT 2001. [https://doi.org/10.1007/3-540-44503-X_20](https://doi.org/10.1007/3-540-44503-X_20).
6. Benjelloun, O., Das Sarma, A., Halevy, A. Y., Theobald, M., & Widom, J. (2008). “Databases with Uncertainty and Lineage.” VLDB Journal. [https://doi.org/10.1007/s00778-007-0080-z](https://doi.org/10.1007/s00778-007-0080-z).
7. [Forms L2 evaluator and receipt CI run](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543).

### Additional literature reviewed

- W3C Provenance Working Group. (2013). PROV Constraints. W3C Recommendation. https://www.w3.org/TR/prov-constraints/.

### Additional literature reviewed

- Green, T. J., Karvounarakis, G., & Tannen, V. (2007). Provenance Semirings. *Proceedings of PODS 2007*, 31–40. https://doi.org/10.1145/1265530.1265535.
- Keshavarz, A. S., Huynh, T. D., & Moreau, L. (2014). Provenance for Online Decision Making. *LNCS 8628*, 44–55. https://doi.org/10.1007/978-3-319-16462-5_4.
- Calvanese, D., et al. (2019). Enriching Ontology-based Data Access with Provenance. *Proceedings of IJCAI 2019*, 1616–1623. https://doi.org/10.24963/ijcai.2019/224.
- Bourgaux, M.-L., et al. (2020). Provenance for the Description Logic ELHr. *Proceedings of IJCAI 2020*, 1862–1869. https://doi.org/10.24963/ijcai.2020/258.
- Chapman, A., Blaustein, B., & Elsaesser, C. (2010). Provenance-based Belief. *Proceedings of the USENIX Workshop on the Theory and Practice of Provenance (TaPP 2010)*. https://www.usenix.org/legacy/event/tapp10/tech/full_papers/chapman.pdf.

