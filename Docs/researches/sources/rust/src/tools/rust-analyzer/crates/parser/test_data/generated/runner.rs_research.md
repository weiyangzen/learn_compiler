# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/generated/runner.rs

## Purpose
Generated test module that binds inline parser fixtures to concrete `#[test]` functions.

## Important APIs/Data Structures
Nested `ok` and `err` modules call `run_and_expect_no_errors`, `run_and_expect_errors`, and edition-specific variants from `tests.rs`.

## Control Flow
Each generated function names one fixture path, runs the shared parser harness, and compares the rendered parse tree against the adjacent expected snapshot.

## Dependencies
Depends on `crate::tests::*` and the parser fixture tree under `test_data/parser/inline`.

## Integration Points
Included from `tests.rs` with `#[path = "../test_data/generated/runner.rs"]`; it turns inline `// test` comments in grammar code into normal Rust unit tests.

## Risks
Generated paths must remain synchronized with fixture filenames and edition annotations. Manual edits will be overwritten by codegen.

## Test/Build Signals
Parser crate test runs compile and execute this runner; missing fixture files or changed parse behavior produce normal test or snapshot failures.
