# Research: sources/rust/library/compiler-builtins/ci/bench-icount.sh

## Purpose
This CI helper runs instruction-count benchmarks with Gungraun/Callgrind and publishes a new baseline artifact.

## Important APIs/Data Structures
Key variables are `target`, `gungraun_home`, `tag`, `failed`, `cargo_args`, and `gungraun_args`. The function `run_icount_benchmarks` accepts extra Cargo args before `--` and Gungraun args after it.

## Control Flow
The script defaults the target to the rustc host, prints machine info, downloads/extracts the latest matching baseline through `ci-util.py locate-baseline`, then runs benchmarks twice: once with architecture features disabled and once with `--features arch`. It records regressions and optionally delegates PR policy to `ci-util.py handle-bench-regressions`.

## Dependencies
It depends on Bash, `rustc`, `awk`, `uname`, `lscpu`, Cargo benches, Gungraun, GitHub Actions env vars (`PR_NUMBER`, `GITHUB_SHA`, `GITHUB_ENV`), and `ci/ci-util.py`.

## Integration Points
The benchmark command targets benches matching `*icount*`, enables `compiler_builtins/unmangled-names`, and produces `baseline-icount-<tag>-<timestamp>-<sha>.tar.xz` for future CI comparisons.

## Risks
Missing baselines are tolerated by `ci-util.py`, but benchmark regressions fail PRs unless explicitly allowed. The `tag` uses only the first target triple component, so similarly named architecture variants share baseline lookup scope.

## Test/Build Signals
Successful runs print no-regression status and set `BASELINE_NAME` in GitHub Actions. Failures exit nonzero after one or more benchmark regressions are not allowed.
