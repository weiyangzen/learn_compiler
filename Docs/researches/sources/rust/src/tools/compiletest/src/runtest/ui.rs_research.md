# Research: sources/rust/src/tools/compiletest/src/runtest/ui.rs

## Purpose
This module implements UI tests, the main diagnostics-oriented compiletest mode. It checks compile status, expected diagnostics, stderr/stdout snapshots, rustfix output, optional program execution, runtime output, and run-result expectations.

## Important APIs/Data Structures
- `TestCx::run_ui_test` is the full UI pipeline.
- `PassFailMode` determines check/build/run and pass/fail/crash expectations.
- Rustfix integration uses `rustfix::{get_suggestions_from_json, apply_suggestions, Filter}`.
- `TestOutput::Compile` and `TestOutput::Run` select expected-output streams.
- `ProcRes` for compile and optional run phases drives failure reporting.

## Control Flow
The runner derives effective pass/fail mode, performs an extra metadata check for `build-fail`, compiles with the right emit and execution target, and validates compile success/failure. It rejects truncated comparable compiler output. It compares compiler stdout/stderr, handles rustfix coverage or fixed-code comparison, and reports blessing hints on snapshot differences.

If the test should run, it executes the binary, optionally compares run stdout/stderr, classifies the exit as pass/fail/crash, and checks it against the declared mode. Finally it checks structured diagnostics, error patterns, forbidden output, and, for rustfix tests, compiles the fixed source to ensure suggestions produce valid code without unexpected diagnostics.

## Dependencies
The file depends on `rustfix`, compiletest `json`, `PassFailMode`, `RunResult`, and many shared runner helpers and enums. It also writes rustfix coverage data to `rustfix_missing_coverage.txt` when configured.

## Integration Points
It is dispatched by `TestMode::Ui`. It uses central rustc command construction, expected-output loading/comparison, diagnostic parsing, run execution, and normalization. It also interacts with compare modes by pruning duplicate outputs and disabling rustfix checks outside the base mode.

## Risks
- UI mode has many directive interactions; changing pass/fail semantics can affect thousands of tests.
- Rustfix suggestion application depends on JSON diagnostics and applicability filtering.
- Runtime pattern checks intentionally use the run `ProcRes` when available so failure context is correct; regressions here reduce debuggability.
- Truncated output is fatal because snapshot comparison would be unreliable.

## Test/Build Signals
Passing UI tests require expected compile status, matching snapshots, matching diagnostic annotations, satisfied error/forbid directives, expected run result for run modes, and valid fixed-code checks when `run-rustfix` is used.
