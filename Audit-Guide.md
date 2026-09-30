# Audit guide

The repository maintains coverage, declaration and dependency evidence alongside the manuscript and Lean sources.

## Authoritative reports

| Report | Contents |
| --- | --- |
| [Paper-to-Lean coverage](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/lean-coverage.md) | Every named paper item, its status and corresponding Lean declarations; tracked labelled equations appear in a separate table |
| [Coverage JSON](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/lean-coverage.json) | Machine-readable ledger, statement hashes, source locations and component mappings |
| [Proved inventory](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/proved-inventory.md) | Formalized components and distinct mapped declarations for each named item |
| [Build and axiom dependencies](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/axiom-dependencies.md) | Full library build, source admission scan and complete committed axiom-check list |
| [Dependency JSON](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/axiom-dependencies.json) | Per-declaration dependencies, verification timestamp and source fingerprints |

## Maintained source maps

| Map | Development |
| --- | --- |
| [core-closure.json](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/maps/core-closure.json) | Intrinsic/core and global reconstruction |
| [probability.json](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/maps/probability.json) | Probability |
| [operator.json](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/maps/operator.json) | Measure and operator observations |
| [realizations.json](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/maps/realizations.json) | Series, topology, matrix, spatial and arithmetic results; equation checks |

These reviewed maps are the maintained inputs to the coverage generator. The generator extracts the named environments from the LaTeX manuscript, joins them to the maps, and produces the coverage ledger, proved inventory and README summary. Its `--lean` option resolves every distinct mapped declaration through the compiled `Sigma` import.

The axiom verifier builds the library and executes the declaration list in [SigmaAxioms.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/SigmaAxioms.lean). It checks that each requested declaration returns exactly one report and that its dependencies belong to the permitted foundational set.

## Reproducing the evidence

[Build and verification](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/wiki/Build-and-Verification) gives the commands for compilation, declaration checks, regeneration and saved-report validation. The repository's [audit guide](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/README.md) documents the reports and their scope.

Historical reviews and milestone records are preserved in [audits/history/](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/tree/main/audits/history), with an [archive guide](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/audits/history/README.md) identifying their provenance and original purpose.
