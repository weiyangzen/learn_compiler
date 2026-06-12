# Research: sources/rust/src/tools/clippy/tests/ui/needless_for_each_fixable.rs

## Purpose

This is a Clippy UI test for `needless_for_each` (`Iterator::for_each` calls whose closures are clearer as `for` loops). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 12 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_for_each`. Functions and methods exercised: `should_lint`, `my_vec`, `should_not_lint`, `print`, `iter`, `main`, `let_desugar`, `do_something`, `single_expr`, `issue15256`, `issue16294`. Local data types and modules: structs `MyStruct`; enums none; traits none; modules `issue14734`. Notable method or associated-call surface: `for_each`, `iter`, `chain`, `into_iter`, `iter_mut`, `keys`, `values`, `as_slice`, `push`. Macros appearing in the fixture include `println`, `vec`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `match`, `for`, and the test relies on compiletest comparing 12 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::collections::HashMap`. Compiletest directives: none. Crate-level attributes configure `warn(clippy::needless_for_each)`, `allow(unused)`, `allow( clippy::let_unit_value, clippy::match_single_binding, clippy::needless_return, clippy::uninlined_format_args )`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_for_each` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_for_each`, the fixture exercises machine-applicable rewrites, so span precision and formatting preservation are central; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 12 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 12.
