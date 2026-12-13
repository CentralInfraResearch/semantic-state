# CIR-03-L2-ORIGIN-INTEGRATION-001 — Existing conformance evidence and V/O boundary

**Status:** source/CI evidence inventory; protocol remains draft and unfrozen  
**Claim:** CIR-03-C001 remains `proposed`  
**Measurement:** no new experiment conducted

## Pinned implementation and CI evidence

The inspected upstream pins are:

- `CentralInfraCore/cic-primitive-forms` commit `3656153ca44cfeb902a5b3b73a6104e7ba325efe`.
- `CentralInfraCore/cic-primitive-engine` commit `91c412d30fd4d510bcf0c9550125fcb84013f840`.

At the Forms pin, `go/l2_engine_test.go` (blob `7942995c17ca6454564173e4a383fe03f9d54ec1`) builds keyed materialization cases and invokes the Engine executable. Its helper `intentOf(m)` emits field values without origin metadata. This is evidence for an existing value-only L2 path (V-like), not proof that the planned paired V/O experiment is integrated.

The pinned Forms CI run [47526432543](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543), job [145693892778](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543/job/145693892778), completed successfully. The job reports the real-engine keyed materialization test and receipt-dump test passing. Its summary records 7 accepted engine-form receipts, 34 altered or foreign receipts refused, and 3 element-evidence cases checked by the Forms verifier but not seen by the Engine verifier. These are counts from that pinned regression suite, not a new experiment or an estimate of field performance.

Relevant Engine files at the Engine pin include `engine/src/plan.rs` (blob `a3934e5188424637b2298f59d48102c2873790e1`), `engine/src/conformance.rs` (blob `d4bb24eb24a06a49098bc0f66f59123e4e9f018e`), and `engine/src/materialized.rs` (blob `d8618a72f1536ff3fc1d6a34eec836ab385d3f0f`). The materialized model represents `Authored`, `SchemaDefault`, and `Derived` origins. In the inspected conformance decision path, values are resolved and compared; an origin-aware decision effect has not been demonstrated.

## Evidence classification

| Question | Current evidence | Status |
|---|---|---|
| Is there a working Forms-to-real-Engine value-only path? | Pinned L2 test and successful CI above | Demonstrated for those keyed vectors |
| Does origin survive in a materialized representation? | Engine materialized types include origin variants | Source-supported |
| Does origin reach and affect the Engine decision? | No executable paired V/O invocation or decision-path evidence identified | Not demonstrated |
| Are the 7 accepted / 34 refused outcomes independent scientific ground truth? | They are existing conformance regression vectors | No; useful regression-oracle seeds only |
| Do the three element-evidence cases establish Engine support? | CI summary says Engine verifier does not see them; Forms verifier checks them | No |

The existing vectors may seed an independently adjudicated casebook. Do not silently relabel them as ground truth: each expected action must be tied to a pinned source rule and adjudicated before a future run. Cases whose source does not determine an action remain `UNVERIFIABLE`.

## Next evidence gate

Before a paired V/O study, demonstrate one shared invocation interface with identical cases and values, show the origin field from Forms output reaching the Engine decision, and provide controls where origin must change the decision and where origin must not change it. Freeze source rule, expected action, case ID, and both condition inputs before running either condition. If origin is only stored or dropped before evaluation, report the O path as unavailable; do not infer a treatment effect.

No current evidence authorizes a confirmatory run, claim promotion, or a conclusion that origin-aware decisions are more accurate.