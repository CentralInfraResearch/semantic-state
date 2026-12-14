# CIR-03 — EVIDENCE-INTEGRATION-001: next-study protocol draft

**State:** draft for review; not preregistered; no experiment authorized or executed.

## Historical evidence and claim boundary

The historical acceptance supports corpus-bounded parity and regression sensitivity. The original origin-aware decision claim still lacks an independent oracle and factorial separation of origin from certainty.

## Minimum future study

Define an independent, source-based oracle before constructing cases. Use a 2×2 design (value origin × observation certainty), include origin-sensitive and insensitive cases, score correctness separately from decision coverage and asymmetric costs, then run end-to-end through the actual Forms→L2→Engine path. Keep missing upstream semantics explicitly blocked.

## Required record before execution

- Exact repository, source commit, workflow/run and artifact IDs; preserve raw artifacts and compute SHA-256 from downloaded bytes.
- Freeze eligibility, exclusions, unit of analysis, grouping/deduplication, outcomes and stopping/adjudication rules before seeing new outcomes.
- Separate implementation and integration checks from empirical outcomes and generalization claims.
- Record failed, skipped, timeout, unavailable and UNVERIFIABLE observations; do not silently remove them.
- Treat reruns/retries over the same source population as repeated executions, not new independent units.
- Keep the existing claim status proposed until a separate scientific review and owner decision.

## Open decisions

- Two runs over the same 355 mutants are repeated executions, not 710 unique mutants
- 28 non-viable mutants excluded; the 3 corrected survivors are classified unreachable/equivalent, not proof of total correctness
- The L2 test demonstrates an information-transfer boundary, not an origin-aware decision experiment
- FULL success does not prove DELTA mode ran; documentation and workflow disagree
- B2 publication/signing is unimplemented

Sample size, candidate selection and success thresholds remain unfrozen. This draft must be reviewed and version-pinned before any confirmatory data collection.
