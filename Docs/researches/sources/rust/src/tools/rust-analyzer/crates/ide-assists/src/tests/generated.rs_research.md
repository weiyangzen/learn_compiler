# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/tests/generated.rs

## Purpose

This generated file contains doctests for assist documentation examples. It is produced by `cargo xtask codegen assists-doc-tests` and should not be edited by hand. Each test calls `check_doc_test` with an assist ID, a before fixture containing a cursor or selection marker, and the expected after text.

## Important APIs/Data Structures

- The file imports `super::check_doc_test`, which lives in `tests.rs`.
- Each `#[test] fn doctest_*()` is a generated Rust test function for one documented assist example.
- Raw string literals hold the before and after fixtures, preserving source text and snippet placeholders.
- Relevant generated tests for this work item include `doctest_unwrap_option_return_type`, `doctest_unwrap_result_return_type`, `doctest_unwrap_tuple`, `doctest_unwrap_type_to_generic_arg`, `doctest_wrap_return_type_in_option`, `doctest_wrap_return_type_in_result`, and `doctest_wrap_unwrap_cfg_attr`.

## Control Flow

At test runtime, each generated function delegates to `check_doc_test`. The helper constructs a fixture database, runs the full public assist registry, finds the assist by exact ID, applies the source change and snippet edit, and compares the resulting text to the expected fixture. The generated cases for this work item cover the basic examples from the corresponding handler doc comments: unwrapping `Option` and `Result` return types, expanding tuple destructuring into separate `let` statements, replacing `Option<i32>` with `i32`, wrapping returns into `Option` or `Result`, and converting `#[derive(Debug)]` into `#[cfg_attr(cfg, derive(Debug))]`.

## Dependencies

This file depends only on the sibling test harness module at the source level, but its generated cases depend indirectly on `lib.rs` registering all documented assist IDs and on handlers producing the exact documented edits. It also depends on fixture directives such as `//- minicore: option` and `//- minicore: result` when semantic assist examples need core types.

## Integration Points

The file is included by `tests.rs` through `mod generated;`. It connects handler documentation comments to executable tests, so changing a handler's `// Assist:` doc block requires regenerating this file. For the listed handlers, these tests validate the public registry path rather than direct handler invocation, which catches missing `lib.rs` registration and ID mismatches.

## Risks

Because the file is generated, manual edits will be overwritten and can drift from handler comments. Exact text comparison makes formatting, whitespace, and snippet placeholders part of the contract. Generated doctests usually cover only the simplest documented example, so they are not a substitute for in-file edge-case tests. They also require assist IDs in comments, handler IDs, and generated test names to stay aligned.

## Test/Build Signals

The main signal is running the generated doctests as part of `cargo test -p ide-assists`. Targeted commands can filter for names such as `doctest_unwrap_tuple`, `doctest_wrap_return_type_in_option`, or `doctest_wrap_unwrap_cfg_attr`. A codegen check or rerun of `cargo xtask codegen assists-doc-tests` should produce no diff when documentation examples and this generated file are synchronized.
