# RLT-EMLINT-001 — Independent verification roadmap

**Status:** Proposed research plan; no RLT results claimed yet  
**Repository:** [thinkthoughts/emlint](https://github.com/thinkthoughts/emlint)  
**Upstream:** [MathysRennela/emlint](https://github.com/MathysRennela/emlint)  
**Baseline:** fork `main` at `743ab24460990734a9d7a9e364c4c44aa966c4f0` (Emlint v0.2.8, December 15, 2026)  
**Research owner:** Reading Level Test (RLT) / thinkthoughts  
**Proposed work branch:** `rlt-emlint-001`

## Research question

Can independently stated, reproducible mathematical and executable checks establish which structural claims made by Emlint hold for a pinned set of detector error models (DEMs), and clearly identify where checks are heuristic, conditional, inconclusive, or beyond their specified scope?

This project assesses Emlint as **an upstream verification target**, not as an RLT backend. It does not assume a defect, presume that passing Emlint certifies a quantum circuit, or treat a Lean theorem about a model as proof that the Python implementation matches that model.

## Why this repository

Emlint v0.2.8 is a Python >=3.10 structural analysis tool for Stim detector error models. The upstream project documents its check catalog, mathematical grounding, limitations, context-sensitive results, stable command-line exit codes (0/1/2/3), and multiple analysis layers. In particular:

- `docs/formal-grounding.md` gives mathematical formulations for individual checks.
- `docs/checks.md`, `docs/context-schema.md`, and `docs/limitations.md` identify applicability and limitations.
- `emlint check`, `emlint relate`, `emlint verify-witness`, `emlint equiv`, and code/circuit modes have different purposes and must not be conflated.
- The README expressly warns that DEM structural checks do **not** certify circuit semantics, decoder success, device fidelity, or code distance.

The reported 31 structural checks are an **upstream release claim**, to inventory and reconcile with the pinned source. No independent count is asserted here.

## Four-layer correspondence

| Layer | Evidence to record |
| --- | --- |
| Convention | Stim DEM syntax, independent-mechanism assumptions, GF(2) operations, probabilities, check applicability, declared context, output contract. |
| Written expression | Original DEM bytes, exact parser interpretation, selected check, optional circuit/code input and context, version/commit. |
| Proved relationship | Lean statements, explicit assumptions, proof replay, axiom audit, and precisely scoped interpretation. |
| Physical record | Emlint run outputs, exit codes, JSON/SARIF, counterexamples, independent oracle outputs, mutation results, resource usage, immutable hashes. |

An output may pass the executable comparison while the *correspondence* to the intended mathematical claim is blocked or inconclusive. Maintain separate verdicts.

## Ordered work packages

### 001A — Reproducible baseline and inventory

1. Freeze upstream commit, tags, source archive hashes, Python and Stim versions, test dependencies, runtime platform, and RLT toolchain.
2. From a fresh clone, install as documented and run the existing non-slow test suite. Record PASS/FAIL/BLOCKED/NOT_RUN, warnings, and elapsed time; do not substitute CI badges for a fresh replay.
3. Inventory registered check IDs, implementations, severity, applicability, expected contexts, and coverage by DEM/circuit/code/relation layer. Reconcile the upstream announcement's 31-check count with code and release notes.
4. Capture CLI exit-code cases 0, 1, 2, 3 using independently recorded fixtures; confirm vacuous/partial/inconclusive flags and JSON output.
5. Produce a baseline report with exact commands, revisions, and hashes.

**Exit gate:** A reproducible inventory and test baseline exists, or an explicit BLOCKED record explains why it cannot be produced.

### 001B — Independent mathematical oracle

Select a small, tractable first set rather than attempting every check at once:

1. **Detectability:** a logical-observable flip implies at least one detector for each effective mechanism.
2. **Null mechanism:** no effective mechanism has empty detector and observable support.
3. **Correctability (pairwise):** equal syndromes imply equal observable signatures; keep the documented caveat that this is not a general distance proof.
4. **Observable independence:** compare rank of observable rows over GF(2) with the declared observable dimension.
5. **Mechanism equivalence / folding:** separately study XOR cancellation and exact-rational probability folding introduced or clarified in v0.2.8.

Define a minimal independent reference model, with explicit distinction between *raw instructions* and *effective/folded mechanisms*. Make context assumptions visible. Do not copy Emlint predicates as the oracle without independent review.

**Exit gate:** Reference predictions for a small suite, including negative controls, are documented before comparisons with Emlint.

### 001C — Lean formalization and independent kernel replay

1. Express the reference predicates in Lean 4, starting from finite sets/vectors and GF(2) operations.
2. Prove bounded or general lemmas as appropriate; label each theorem's assumptions and scope.
3. Run RLT kernel verification and an independent checker where supported; list unsupported declarations as BLOCKED instead of counting them as passes.
4. Audit theorem-to-executable correspondence by explicitly mapping DEM fixtures and Python outputs to the theorem inputs and conclusions.
5. Record axioms, proof trust boundaries, toolchain versions, and independent replay commands.

**Exit gate:** At least one nontrivial property has an independently replayable proof plus a checked, non-handwaved input/output mapping. Otherwise publish the exact obstacle.

### 001D — Adversarial and differential tests

Build deterministic generators and shrinkable reproducers for:

- empty DEMs, vacuous results, missing declared observables and undeclared context;
- duplicate targets, repeated signatures, XOR cancellation, zero-effect or high-probability mechanisms;
- same-syndrome/different-logical-signature pairs;
- detector and observable relabeling with and without an explicit map;
- malformed input and invalid probability bounds;
- known `REPEAT` structures and comparison time-budget boundaries, when applicable.

Separate **semantic mutations**, **presentation-only changes**, and **invalid-input controls**. For each case, record an expected verdict established by the independent oracle, the actual Emlint result, and a minimal counterexample. Inconclusive/skipped/error-to-run is not PASS. Avoid characterizing legitimate heuristic warnings as defects.

**Exit gate:** Every claimed discrepancy is reproducible at a pinned upstream revision and independently classified. Zero discrepancies is also a publishable result.

### 001E — Reciprocal verification and upstream handoff

1. Package executable replay scripts, fixture manifests, SHA-256 digests, machine-readable verdict rows, and a one-page results summary.
2. Include a per-check disagreement list *verbatim*, even if empty; distinguish RLT verification from Emlint acceptance.
3. Repeat the baseline in a clean environment and compare the recorded artifacts.
4. Only then consider a narrowly scoped upstream issue or PR, with minimal reproducer, actual/expected behavior, tested revision, limitations, and explicit attribution.
5. Publish a concise RLT research page linking the exact evidence commit; do not imply upstream endorsement.

**Exit gate:** An independent reviewer can reproduce every published PASS and disagreement from the pinned inputs.

## Verdict semantics

| Verdict | Meaning |
| --- | --- |
| PASS | A named check or proof passed under the stated input, toolchain, assumptions and expected result. |
| FAIL | A reproducible actual/expected mismatch, test failure or proof obligation failure. |
| BLOCKED | A required dependency, interface, checker or correspondence step prevents evaluation. |
| INCONCLUSIVE | The method executed but could not establish the proposed property. |
| NOT_RUN | The step has not been executed. |

Additionally track `upstream_status` (unsubmitted/open/merged/closed), `verification_status` (independently replayed or not), and `scope` (DEM structure, circuit semantics, code semantics, or relation). Never promote a warning or skipped result into a proof.

## Suggested artifact tree

```text
research/rlt-emlint-001/
  README.md                   # pinned baseline and reproduction entry point
  manifest.json               # source/toolchain refs and input hashes
  requirements-lock.txt       # reproducible environment
  checks-inventory.csv        # IDs, layers, assumptions, severity
  fixtures/                   # small positive/negative/invalid DEMs
  oracle/                     # independent executable reference
  lean/                       # formal statements, proofs, checks
  mutations/                  # cases and expectations
  logs/                       # raw execution records
  results.jsonl               # verdict per test/check and run metadata
  SHA256SUMS
  REPORT.md                   # counts, disagreements, limitations
```

This tree is **planned**, not yet created.

## Immediate next action

Start **001A** on a dedicated work branch, without changing the upstream-derived `main`: pin the baseline; run tests; enumerate checks and contexts; record commands, dependency versions and initial expected/observed behavior. Before any proposed fix, investigate whether the behavior is explicitly documented or requires additional context.

## Sources, attribution, and boundaries

- [Emlint upstream README](https://github.com/MathysRennela/emlint/blob/main/README.md)
- [Formal grounding](https://github.com/MathysRennela/emlint/blob/main/docs/formal-grounding.md)
- [Check catalog](https://github.com/MathysRennela/emlint/blob/main/docs/checks.md)
- [Context schema](https://github.com/MathysRennela/emlint/blob/main/docs/context-schema.md)
- [Limitations](https://github.com/MathysRennela/emlint/blob/main/docs/limitations.md)
- [Release history](https://github.com/MathysRennela/emlint/blob/main/CHANGELOG.md)

Upstream software and associated original research are by Mathys Rennela and contributors; Emlint is Apache-2.0 licensed. RLT-specific research and findings, if any, must be separately attributed. This roadmap makes **no** claim of completed proof, independently confirmed defect, or collaboration approval.
