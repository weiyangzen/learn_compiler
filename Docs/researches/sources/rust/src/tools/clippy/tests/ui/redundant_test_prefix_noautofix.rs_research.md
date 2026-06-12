# Research: sources/rust/src/tools/clippy/tests/ui/redundant_test_prefix_noautofix.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_test_prefix`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 20 expects `redundant_test_prefix` near `fn test_f3() {`; line 29 expects `redundant_test_prefix` near `fn test_f4() {`; line 40 expects `redundant_test_prefix` near `fn test_f5() {`; line 54 expects `redundant_test_prefix` near `fn test_f6() {`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_test_prefix`.
- Imports and external crates: `use m1::f6`, `use m1::f7`, `use m3::*`, `use super::*`.
- Defined functions, types, constants, or macros include `main`, `f1`, `test_f2`, `test_f3`, `test_f4`, `f5`, `test_f5`, `f6`, `f7`, `test_f6`, `test_f8`, `f`.
- Important APIs and operations exercised include `main`, `f1`, `test_f2`, `test_f3`, `test_f4`, `f5`, `test_f5`, `f6`, `f7`, `test_f6`, `test_f8`, `f`, `test_f`, `a.map`.

## Control Flow
- Top-level flow is organized around ``f1`, `test_f2`, `test_f3`, `test_f4`, `f5`, `test_f5`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix: name conflicts`.
- Rust dependencies are visible through imports: `use m1::f6`, `use m1::f7`, `use m3::*`, `use super::*`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use m1::f6`, `use m1::f7`, `use m3::*`, `use super::*`.

## Risks
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- Expected behavior is tied to ``redundant_test_prefix``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 33 `//~` expectation marker(s) for `redundant_test_prefix`.
- UI directives present: `//@no-rustfix: name conflicts`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

