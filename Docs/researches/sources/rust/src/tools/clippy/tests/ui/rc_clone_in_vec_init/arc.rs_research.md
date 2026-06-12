# Research: sources/rust/src/tools/clippy/tests/ui/rc_clone_in_vec_init/arc.rs
## Purpose
- This source is a focused Clippy UI coverage for `rc_clone_in_vec_init`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 10 expects `rc_clone_in_vec_init` near `let v = vec![Arc::new("x".to_string()); 2];`; line 19 expects `rc_clone_in_vec_init` near `let v = vec![Arc::new("x".to_string()); 2];`; line 26 expects `rc_clone_in_vec_init` near `let v = vec![`; line 38 expects `rc_clone_in_vec_init` near `let v1 = vec![`.

## Important APIs/Data Structures
- Primary lint surface: `rc_clone_in_vec_init`.
- Suppressed helper lints: `useless_vec`.
- Imports and external crates: `use std::sync::{Arc, Mutex}`.
- Defined functions, types, constants, or macros include `main`, `should_warn_simple_case`, `should_warn_simple_case_with_big_indentation`, `should_warn_complex_case`, `should_not_warn_custom_arc`, `new`, `should_not_warn_vec_from_elem_but_not_arc`, `should_not_warn_vec_macro_but_not_from_elem`, `Arc`.
- Important APIs and operations exercised include `main`, `should_warn_simple_case`, `Arc::new`, `to_string`, `should_warn_simple_case_with_big_indentation`, `dbg!`, `should_warn_complex_case`, `std::sync::Arc::new`, `Mutex::new`, `should_not_warn_custom_arc`, `new`, `should_not_warn_vec_from_elem_but_not_arc`, `String::new`, `Box::new`.

## Control Flow
- Top-level flow is organized around ``should_warn_simple_case`, `should_warn_simple_case_with_big_indentation`, `should_warn_complex_case`, `should_not_warn_custom_arc`, `new`, `should_not_warn_vec_from_elem_but_not_arc`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix: overlapping suggestions`.
- Rust dependencies are visible through imports: `use std::sync::{Arc, Mutex}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::sync::{Arc, Mutex}`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- Expected behavior is tied to ``rc_clone_in_vec_init``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 4 `//~` expectation marker(s) for `rc_clone_in_vec_init`.
- UI directives present: `//@no-rustfix: overlapping suggestions`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

