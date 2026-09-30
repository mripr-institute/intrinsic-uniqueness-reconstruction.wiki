# Formal reconstruction in Lean 4

The paper provides the mathematical proofs. Lean kernel typechecking verifies their formal reconstruction under the stated hypotheses. The coverage maps identify the Lean declarations corresponding to each named paper result.

## Verified inventory

The inventory below is taken from the repository's generated coverage summary at [revision f91686b](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/tree/f91686b8873dc80f2f00fa93b567d07a1d427330), verified on 30 September 2026. The [coverage ledger](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/lean-coverage.md) and [proved inventory](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/proved-inventory.md) provide the detailed mappings.

| Coverage measure | Current inventory |
| --- | --- |
| Tracked named paper items | 80 (2 definitions and 78 named results) |
| Fully formalized named results | **78/78** |
| Tracked labelled equations | **15/15 complete** |
| Partial / missing named results | **0 / 0** |
| Distinct declarations mapped to named items | **2,039** (including definitions and helpers) |
| Distinct declarations checked across named items and equations | 2,057 |

A paper result can require definitions, supporting lemmas, analytic and measure-theoretic infrastructure, domain proofs and countermodels. Each is separately encoded and typechecked. The declaration inventory counts these components; the named-result inventory counts the paper's mathematical results.

## Build and dependency verification

The [verification report](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/axiom-dependencies.md) records:

- Successful build of the complete `SigmaFormalization` library.
- No `sorry`, `admit`, `sorryAx` or project axiom declarations in the source scan.
- All **2,537** requested reports from `SigmaAxioms.lean` received and checked.
- Transitive axiom dependencies limited to `Classical.choice`, `Quot.sound` and `propext`.

The [machine-readable report](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/axiom-dependencies.json) records the verified source fingerprints and dependencies for each declaration in the committed axiom-check list.

## Navigating the Lean development

| Entry point | Role |
| --- | --- |
| [Sigma.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/Sigma.lean) | Complete umbrella import |
| [SigmaBase.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaBase.lean) | Intrinsic algebraic and convex primitives |
| [SigmaReconstruction.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaReconstruction.lean) | Differential reconstruction |
| [SigmaPresentations.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaPresentations.lean) | Exact presentations and reversible transformations |
| [SigmaCore.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaCore.lean) | Intrinsic analytic core |
| [SigmaProbability.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaProbability.lean) | Probability development |
| [SigmaFormalSeries.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaFormalSeries.lean) | Formal-series development |
| [SigmaRealizations.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaRealizations.lean) | Realization development |

To locate a particular paper result, use its label in the [proved inventory](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/proved-inventory.md), then follow the mapped declaration names into the [Lean source tree](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/tree/main/lean).

See [Build and verification](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/wiki/Build-and-Verification) for reproduction commands.
