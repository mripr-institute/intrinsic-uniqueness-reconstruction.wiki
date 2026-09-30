# Build and verification

## Requirements

- Git.
- Python 3.10 or newer.
- An `elan` installation providing `lean` and `lake`.
- Network access for the initial dependency setup.

The project pins **Lean 4.14.0** in [lean-toolchain](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/lean-toolchain). The mathlib revision is pinned in [lakefile.lean](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/lakefile.lean) and [lake-manifest.json](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/lean/lake-manifest.json).

## Obtain the sources and dependency cache

```sh
git clone https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction.git
cd intrinsic-uniqueness-reconstruction
cd lean
lake build cache
lake env lean --run .lake/packages/mathlib/Cache/Main.lean get
cd ..
```

Running the cache program through Lean avoids the macOS loader failure observed with the pinned toolchain's compiled cache executable. These setup commands were verified during repository housekeeping.

## Full verification

Run from the repository root:

```sh
python3 lean/Verify.py
python3 scripts/rebuild_coverage.py --check --lean --require-complete
python3 scripts/check_docs.py
```

| Command | Checks |
| --- | --- |
| `Verify.py` | Source admission scan, complete library build and full committed axiom-check list |
| `rebuild_coverage.py --check --lean --require-complete` | Generated reports and README summary, mapped declaration resolution, and complete named-result/equation coverage |
| `check_docs.py` | Repository-local Markdown links, heading and line anchors, and maintained map references |

The full axiom scan can take substantially longer than a cached build. Raw build and axiom logs are written to `lean/.lake/build.log` and `lean/.lake/axioms.log`.

## Build alone

```sh
python3 lean/Build.py
```

The equivalent command from `lean/` is `lake build SigmaFormalization`. The wrapper retains project warnings and errors while filtering cached mathlib docstring-linter messages. Use `python3 lean/Build.py --all-warnings` to display the complete log.

## Regenerate the reports

From the repository root:

```sh
python3 scripts/rebuild_coverage.py --write
python3 scripts/rebuild_coverage.py --check --lean --require-complete
python3 lean/Verify.py --write-report
python3 lean/Verify.py --check-report
python3 scripts/check_docs.py
```

`--write-report` runs the complete build and axiom scan before writing fresh verification evidence. `--check-report` validates the saved fingerprints and report consistency against the current sources without rerunning Lean.

The [tooling guide](https://github.com/mripr-institute/intrinsic-uniqueness-reconstruction/blob/main/scripts/README.md) also documents the historical symbolic and graph diagnostics and the manuscript publication command.
