# Research: sources/rust/src/tools/clippy/tests/ui/redundant_locals.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_locals`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 14 expects `redundant_locals` near `let x = x;`; line 20 expects `redundant_locals` near `let mut x = x;`; line 51 expects `redundant_locals` near `let x = x;`; line 57 expects `redundant_locals` near `let x = x;`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_locals`.
- Suppressed helper lints: `no_effect`, `needless_pass_by_ref_mut`.
- Imports and external crates: `extern crate proc_macros`, `use proc_macros::{external, with_span}`, `use std::sync::Mutex`.
- Defined functions, types, constants, or macros include `main`, `immutable`, `mutable`, `upgraded_mutability`, `downgraded_mutability`, `shadow_mutation`, `coercion`, `parameter`, `many`, `interleaved`, `block`, `closure`.
- Important APIs and operations exercised include `main`, `immutable`, `mutable`, `upgraded_mutability`, `downgraded_mutability`, `shadow_mutation`, `coercion`, `parameter`, `many`, `interleaved`, `block`, `closure`, `consequential_drop_order`, `Mutex::new`.

## Control Flow
- Top-level flow is organized around ``immutable`, `mutable`, `upgraded_mutability`, `downgraded_mutability`, `shadow_mutation`, `coercion`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Rust dependencies are visible through imports: `extern crate proc_macros`, `use proc_macros::{external, with_span}`, `use std::sync::Mutex`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- External surface in this file is limited to `extern crate proc_macros`, `use proc_macros::{external, with_span}`, `use std::sync::Mutex`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``redundant_locals``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 14 `//~` expectation marker(s) for `redundant_locals`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

