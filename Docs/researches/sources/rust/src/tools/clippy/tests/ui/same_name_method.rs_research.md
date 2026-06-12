# Research: sources/rust/src/tools/clippy/tests/ui/same_name_method.rs
## Purpose
- This source is a focused Clippy UI coverage for `same_name_method`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 21 expects `same_name_method` near `fn foo() {}`; line 36 expects `same_name_method` near `fn clone() {}`; line 47 expects `same_name_method` near `fn foo() {}`; line 62 expects `same_name_method` near `fn foo() {}`.

## Important APIs/Data Structures
- Primary lint surface: `same_name_method`.
- Imports and external crates: `use crate::T1`, `use crate::{T1, T2}`.
- Defined functions, types, constants, or macros include `foo`, `clone`, `main`, `S`, `T1`, `T2`, `T3`.
- Important APIs and operations exercised include `foo`, `clone`, `main`.

## Control Flow
- Top-level flow is organized around ``foo`, `clone`, `S`, `T1`, `T2`, `T3`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use crate::T1`, `use crate::{T1, T2}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use crate::T1`, `use crate::{T1, T2}`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``same_name_method``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 6 `//~` expectation marker(s) for `same_name_method`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

