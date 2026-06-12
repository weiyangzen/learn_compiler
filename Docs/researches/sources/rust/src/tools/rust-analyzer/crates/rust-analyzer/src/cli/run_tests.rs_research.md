# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/run_tests.rs

## Purpose
This file implements the `run-tests` CLI command, which discovers Rust test functions in a project and executes them through rust-analyzer's MIR interpreter rather than `cargo test`.

## Important APIs/Data Structures
`flags::RunTests::run` is the command entrypoint. `all_modules` traverses local crate modules. The command uses `hir::Function::is_test`, `is_ignore`, and `eval`, plus `full_name_of_item` for display.

## Control Flow
The command loads a workspace with test cfg enabled, gathers function declarations from local modules, filters for tests, and executes each non-ignored test via `test.eval`. It formats source spans as `file://...#line:col`, counts pass/fail/ignored outcomes, and prints per-test and aggregate timing.

## Dependencies
It depends on HIR, HIR type database APIs, project loading, source database line indexing, `profile::StopWatch`, and CLI helpers.

## Integration Points
This command connects project loading, HIR test discovery, and MIR interpreter execution. It is a developer/debugging tool rather than a Cargo-compatible full test runner.

## Risks
MIR interpreter coverage may differ from rustc and Cargo test behavior. The pass criterion is the exact trimmed output string `pass`, which is a narrow convention. Proc macros and build scripts are always enabled through sysroot/default settings.

## Test/Build Signals
Runtime output lists each test, its result, final pass/fail/ignore counts, and elapsed timings. There are no local unit tests.
