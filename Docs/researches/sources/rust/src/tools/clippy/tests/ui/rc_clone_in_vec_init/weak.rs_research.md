# Research: sources/rust/src/tools/clippy/tests/ui/rc_clone_in_vec_init/weak.rs
## Purpose
- This source is a focused Clippy UI coverage for `rc_clone_in_vec_init`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 11 expects `rc_clone_in_vec_init` near `let v = vec![SyncWeak::<u32>::new(); 2];`; line 14 expects `rc_clone_in_vec_init` near `let v2 = vec![UnSyncWeak::<u32>::new(); 2];`; line 17 expects `rc_clone_in_vec_init` near `let v = vec![Rc::downgrade(&Rc::new("x".to_string())); 2];`; line 20 expects `rc_clone_in_vec_init` near `let v = vec![Arc::downgrade(&Arc::new("x".to_string())); 2];`.

## Important APIs/Data Structures
- Primary lint surface: `rc_clone_in_vec_init`.
- Suppressed helper lints: `useless_vec`.
- Imports and external crates: `use std::rc::{Rc, Weak as UnSyncWeak}`, `use std::sync::{Arc, Mutex, Weak as SyncWeak}`.
- Defined functions, types, constants, or macros include `main`, `should_warn_simple_case`, `should_warn_simple_case_with_big_indentation`, `should_warn_complex_case`, `should_not_warn_custom_weak`, `new`, `should_not_warn_vec_from_elem_but_not_weak`, `should_not_warn_vec_macro_but_not_from_elem`, `Weak`.
- Important APIs and operations exercised include `main`, `should_warn_simple_case`, `new`, `Rc::downgrade`, `Rc::new`, `to_string`, `Arc::downgrade`, `Arc::new`, `should_warn_simple_case_with_big_indentation`, `dbg!`, `should_warn_complex_case`, `Mutex::new`, `should_not_warn_custom_weak`, `Weak::new`.

## Control Flow
- Top-level flow is organized around ``should_warn_simple_case`, `should_warn_simple_case_with_big_indentation`, `should_warn_complex_case`, `should_not_warn_custom_weak`, `new`, `should_not_warn_vec_from_elem_but_not_weak`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.
- The UI harness is told not to apply rustfix because suggestions are intentionally overlapping, ambiguous, or otherwise unfixable.

## Dependencies
- Compiletest directives: `//@no-rustfix: overlapping suggestions`.
- Rust dependencies are visible through imports: `use std::rc::{Rc, Weak as UnSyncWeak}`, `use std::sync::{Arc, Mutex, Weak as SyncWeak}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::rc::{Rc, Weak as UnSyncWeak}`, `use std::sync::{Arc, Mutex, Weak as SyncWeak}`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Rustfix output is deliberately disabled, so changing suggestion applicability may require updating test directives and stderr expectations.
- Expected behavior is tied to ``rc_clone_in_vec_init``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 8 `//~` expectation marker(s) for `rc_clone_in_vec_init`.
- UI directives present: `//@no-rustfix: overlapping suggestions`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- Rustfix is explicitly disabled for this fixture.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

