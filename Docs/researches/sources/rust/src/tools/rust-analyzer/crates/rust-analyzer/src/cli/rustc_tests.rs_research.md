# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/rustc_tests.rs

## Purpose
This file implements the `rustc-tests` CLI command, which compares rust-analyzer diagnostics against selected Rust compiler UI tests under `tests/ui`.

## Important APIs/Data Structures
`Tester` owns an `AnalysisHost`, root file, pass/ignore/fail counts, and stopwatch. `string_to_diagnostic_code_leaky` interns dynamic rustc error codes into `DiagnosticCode::RustcHardError`. `detect_errors_from_rustc_stderr_file` parses expected error-code counts from `.stderr` files. `IGNORED_TESTS` and `SUPPORTED_DIAGNOSTICS` constrain the tested subset.

## Control Flow
`Tester::new` creates a detached temporary Rust file with sysroot data and loads it as a workspace. `Tester::test` skips auxiliary/ignored/unsupported cases, reads each UI test into the root file, runs full diagnostics on a large-stack scoped thread with a timeout, counts supported hard errors, compares actual to expected, and records pass/fail/ignore. `flags::RustcTests::run` walks `rustc_repo/tests/ui`, applies an optional filter, and runs each `.rs` file through the tester.

## Dependencies
It depends on HIR database change APIs, IDE diagnostics, project-model sysroot/target-data loading, `load_cargo`, `walkdir`, `profile`, and `rustc_hash`.

## Integration Points
This is a compatibility harness between rust-analyzer diagnostics and rustc UI expectations. It reuses real rustc test files but runs them through a single detached rust-analyzer file model.

## Risks
The stderr parser is simple string scanning for `error[E....]`. Many tests are ignored due to unsupported features, aux crates, modules, proc macros, hangs, or unsupported diagnostics. Timeout cancellation cannot reliably stop all solver hangs. The leak-based diagnostic code construction is intentional but permanent per thread.

## Test/Build Signals
Runtime output prints per-file PASS/FAIL/IGNORE/PANIC/CANCELLED status and final counts. `RA_METRICS` reports failed tests and total testing time.
