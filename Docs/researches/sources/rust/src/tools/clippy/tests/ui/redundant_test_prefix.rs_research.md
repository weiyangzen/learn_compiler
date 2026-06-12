# Research: sources/rust/src/tools/clippy/tests/ui/redundant_test_prefix.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_test_prefix`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 18 expects `redundant_test_prefix` near `fn test_f3() {`; line 27 expects `redundant_test_prefix` near `fn test_f4() {`; line 40 expects `redundant_test_prefix` near `fn test_f6() {`; line 55 expects `redundant_test_prefix` near `fn test_foo() {`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_test_prefix`.
- Imports and external crates: `use m1::f5`, `use super::*`.
- Defined functions, types, constants, or macros include `main`, `f1`, `test_f2`, `test_f3`, `test_f4`, `f5`, `test_f6`, `test_foo`, `test_foo_with_call`, `test_f1`, `test_f5`, `not_op`.
- Important APIs and operations exercised include `main`, `f1`, `test_f2`, `test_f3`, `test_f4`, `f5`, `test_f6`, `test_foo`, `test_foo_with_call`, `test_f1`, `test_f5`, `is_in_test_function`, `is_test_function`, `not_op`.

## Control Flow
- Top-level flow is organized around ``f1`, `test_f2`, `test_f3`, `test_f4`, `f5`, `test_f6`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use m1::f5`, `use super::*`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use m1::f5`, `use super::*`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``redundant_test_prefix``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 19 `//~` expectation marker(s) for `redundant_test_prefix`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

