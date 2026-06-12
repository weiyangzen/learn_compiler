# Research: sources/rust/src/tools/clippy/tests/ui/reserve_after_initialization.rs
## Purpose
- This source is a focused Clippy UI coverage for `reserve_after_initialization`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 11 expects `reserve_after_initialization` near `let mut v1: Vec<usize> = vec![];`; line 19 expects `reserve_after_initialization` near `let mut v2: Vec<usize> = vec![];`; line 38 expects `reserve_after_initialization` near `v5 = Vec::new();`.

## Important APIs/Data Structures
- Primary lint surface: `reserve_after_initialization`.
- Imports and external crates: `extern crate proc_macros`, `use proc_macros::{external, with_span}`.
- Defined functions, types, constants, or macros include `standard`, `capacity_as_expr`, `vec_init_with_argument`, `called_with_capacity`, `assign_expression`, `in_macros`.
- Important APIs and operations exercised include `standard`, `v1.reserve`, `capacity_as_expr`, `v2.reserve`, `vec_init_with_argument`, `v3.reserve`, `called_with_capacity`, `Vec::with_capacity`, `assign_expression`, `Vec::new`, `v5.reserve`, `in_macros`, `v.reserve`.

## Control Flow
- Top-level flow is organized around ``standard`, `capacity_as_expr`, `vec_init_with_argument`, `called_with_capacity`, `assign_expression`, `in_macros`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Rust dependencies are visible through imports: `extern crate proc_macros`, `use proc_macros::{external, with_span}`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- External surface in this file is limited to `extern crate proc_macros`, `use proc_macros::{external, with_span}`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``reserve_after_initialization``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 3 `//~` expectation marker(s) for `reserve_after_initialization`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

