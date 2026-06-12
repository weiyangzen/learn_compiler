# Research: sources/rust/library/compiler-builtins/ci/ci-util.py

## Purpose
This Python utility centralizes CI matrix generation, PR directive parsing, benchmark baseline lookup/download/extraction, and benchmark regression policy.

## Important APIs/Data Structures
Important types are `PrCfg`, `PrInfo`, `FunctionDef`, and `Context`. Commands are `generate-matrix`, `locate-baseline`, and `handle-bench-regressions`. Constants include `DEFAULT_BRANCH`, `WORKFLOW_NAME`, `ARTIFACT_PREFIX`, `IGNORE_FILES`, `TRIGGER_LIBM_CI_FILE_PAT`, and `TYPES`.

## Control Flow
`Context` determines changed files from GitHub PR merge refs, loads `etc/function-definitions.json`, maps changed sources to routines, and emits workflow outputs for extensive libm tests. `PrCfg` scans PR body directives such as `ci: skip-extensive`, `ci: extra-extensive=...`, and `ci: allow-regressions`. `locate_baseline` queries GitHub Actions via `gh`, optionally downloads matching artifacts, extracts the newest archive, and prints a short summary. `handle_bench_regressions` exits successfully only when the PR body allows regressions.

## Dependencies
It depends on Python 3, `git`, `gh`, `tar`, JSON data under `etc/function-definitions.json`, GitHub environment variables, and repository layout relative to `ci/`.

## Integration Points
`bench-icount.sh` calls baseline and regression commands. GitHub workflow steps consume the `extensive_matrix` and `may_skip_libm_ci` outputs from `generate-matrix`.

## Risks
The changed-file algorithm assumes GitHub PR merge refs have exactly two parents. Unexpected PR directives are fatal. Excessive extensive tests fail unless the PR opts into many tests, which protects CI time but can block broad refactors.

## Test/Build Signals
Operational signals are printed JSON outputs, stderr diagnostics, nonzero exits for invalid directives or too many tests, and successful artifact extraction summaries.
