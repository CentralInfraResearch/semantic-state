# CIR-03-L2-ORIGIN-INTEGRATION-001 — Existing conformance evidence and V/O boundary

**Status:** source/CI evidence inventory; protocol remains draft and unfrozen  
**Claim:** CIR-03-C001 remains `proposed`  
**Measurement:** no new experiment conducted

## Pinned implementation and CI evidence

The source and execution pins have distinct roles:

- Forms source and L2 harness: `CentralInfraCore/cic-primitive-forms` commit `3656153ca44cfeb902a5b3b73a6104e7ba325efe`.
- Engine executable actually built by that Forms L2 CI: `CentralInfraCore/cic-primitive-engine` commit `109d3e2b57b7b21bef3c5e29e2f2335e422b9860`, from Forms' `testdata/p5/l2-engine-pin.txt` (blob `3d984275d91fec5ccfd31444ed8a19d51e44510b`) and `.github/workflows/l2-engine.yml` (blob `bd353f722b7dcb22ab269ceb196a276e27edf24d`).
- Engine Rust source pin reviewed separately for the protocol: `91c412d30fd4d510bcf0c9550125fcb84013f840`. This is not the Engine revision executed by Forms L2 CI.

At the Forms pin, `go/materialize_keyed.go` (blob `250175dbd4534bc07a88e0ad551b790d1a7aa092`) constructs materialized fields with `authored` or `schema_default` provenance and includes provenance in its projection/digest. The L2 test `go/l2_engine_test.go` (blob `7942995c17ca6454564173e4a383fe03f9d54ec1`) then converts that output through `intentOf(m)`, which emits only each field's `Key` and `Value`. It discards provenance, capability, and the Forms projection digest before creating the protocol-2 request.

The Forms CI run [47526432543](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543), job [145693892778](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543/job/145693892778), completed successfully. Its log checks out the Forms commit above and builds the real Go evaluator from Engine commit `109d3e2b57b7b21bef3c5e29e2f2335e422b9860`. The job reports the real-engine keyed materialization test and receipt-dump test passing. Its summary records 7 accepted engine-form receipts, 34 altered or foreign receipts refused, and 3 element-evidence cases checked by the Forms verifier but not seen by the Engine verifier. These are counts from that pinned regression suite, not a new experiment or an estimate of field performance.

The actual Engine evaluator source at `109d3e2b...` includes `go/evalcli/v2.go` (blob `8f507a48ec316cf6f43f8b9df466dfc7f45367fc`), `go/evalcli/evalcli.go` (blob `46e22868c37323ad47fcfd27c63833bae88a1f4b`), and `go/plan/plan_v2.go` (blob `a7750e804752fe1ebd54f64b818f9f21786bf7f7`). Protocol 2 accepts `intent` as a plain map. The adapter's `build` path wraps every incoming intent value as `Authored`; it does not parse an origin field. The plan resolves `MaterializedField.Value()` and compares values. Thus origin is neither carried in the L2 request nor consulted by this Engine decision path. The Engine's separate materialized model can represent provenance, and its projections can digest it, but that is not evidence that the L2 decision consumes it.

The separately reviewed Rust source pin `91c412d...` has `engine/src/plan.rs` blob `a3934e5188424637b2298f59d48102c2873790e1` and `engine/src/materialized.rs` blob `d8618a72f1536ff3fc1d6a34eec836ab385d3f0f`. Its evaluator resolves field values for comparison. This yields a source-derived **origin-insensitive control candidate** at the Rust API: hold value, coverage, and plan fixed; vary intent evidence between `Authored(v)` and `SchemaDefault(v)`; the same `value()` reaches the same comparator. This is not a run, not the Forms L2 Go evaluator, and not an independent scientific oracle. No source contract was found that specifies an origin-sensitive action difference.

## Evidence classification

| Question | Current evidence | Status |
|---|---|---|
| Is there a working Forms-to-real-Engine value-only path? | Pinned L2 test and successful CI above | Demonstrated for those keyed vectors |
| Does Forms produce origin? | Keyed materialization records authored/default provenance and includes it in the projection digest | Source-supported |
| Does origin survive the actual Forms→L2 request? | `intentOf(m)` forwards only values; the protocol-2 request has a plain intent map | No |
| Does the Engine L2 adapter receive origin? | It constructs every intent as Authored from the values-only map | No |
| Does origin affect the L2 decision? | The plan resolves field values and applies conformance comparisons; no origin branch is in this path | Not demonstrated; source indicates value-only decision behavior |
| Are the 7 accepted / 34 refused outcomes independent scientific ground truth? | They are existing conformance regression vectors | No; useful regression-oracle seeds only |
| Do the three element-evidence cases establish Engine support? | CI summary says Engine verifier does not see them; Forms verifier checks them | No |

The existing vectors may seed an independently adjudicated casebook. Do not silently relabel them as ground truth: each expected action must be tied to a pinned source rule and adjudicated before a future run. Cases whose source does not determine an action remain `UNVERIFIABLE`.

## Next evidence gate

Before a paired V/O study, demonstrate one shared invocation interface with identical cases and values, show the origin field from Forms output reaching the Engine decision, and provide controls where origin must change the decision and where origin must not change it. Freeze source rule, expected action, case ID, and both condition inputs before running either condition. If origin is only stored or dropped before evaluation, report the O path as unavailable; do not infer a treatment effect.

## Source finding and implementation boundary

The origin-aware path is **blocked in the existing upstream interface**. Forms computes origin, but the tested L2 bridge strips it; the Engine evaluator then hardcodes incoming values as authored. Consequently, the current upstream L2 path cannot execute the proposed O condition. Building a local wrapper that injects provenance or changes the Engine interpretation would create surrogate semantics, which this investigation did not do.

No paired V/O execution was performed. The Rust source supports one unexecuted origin-insensitive control candidate described above; the existing Forms L2 path cannot carry the differing origin into its request. No origin-sensitive empirical ground-truth case was found: the contracts establish provenance labels but do not define an action that must change when only origin changes. Therefore an origin-sensitive oracle cannot be honestly derived from these pins. The existing conformance receipt counts remain regression evidence, not ground truth.

The protocol's Engine pin correction is recorded separately below: the Rust pin `91c412d...` is not the evaluator executed by the Forms L2 CI; that job ran Go Engine `109d3e2...`.

No current evidence authorizes a confirmatory run, claim promotion, or a conclusion that origin-aware decisions are more accurate. CIR-03-C001 remains `proposed`.