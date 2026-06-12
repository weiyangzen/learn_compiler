# Research: sources/rust/src/tools/clippy/tests/ui/ptr_as_ptr.rs
## Purpose
- This source is a focused Clippy UI coverage for `ptr_as_ptr`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 19 expects `ptr_as_ptr` near `*unsafe { Box::from_raw(Box::into_raw(Box::new(o)) as *mut super::issue_11278_a::T<String>) }`; line 29 expects `ptr_as_ptr` near `let _ = ptr as *const i32;`; line 31 expects `ptr_as_ptr` near `let _ = mut_ptr as *mut i32;`; line 37 expects `ptr_as_ptr` near `let _ = *ptr_ptr as *const i32;`.

## Important APIs/Data Structures
- Primary lint surface: `ptr_as_ptr`.
- Suppressed helper lints: `unnecessary_cast`, `transmute_null_to_fn`.
- Imports and external crates: `extern crate proc_macros`, `use proc_macros::{external, inline_macros, with_span}`, `use std::ptr`, `use core::ptr`.
- Defined functions, types, constants, or macros include `f`, `main`, `_msrv_1_37`, `_msrv_1_38`, `use_path_mut`, `full_path_mut`, `core_path_mut`, `full_core_path_mut`, `use_path`, `full_path`, `core_path`, `full_core_path`.
- Important APIs and operations exercised include `f`, `Box::from_raw`, `Box::into_raw`, `Box::new`, `main`, `inline!`, `external!`, `with_span!`, `_msrv_1_37`, `_msrv_1_38`, `use_path_mut`, `ptr::null_mut`, `full_path_mut`, `std::ptr::null_mut`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Rust dependencies are visible through imports: `extern crate proc_macros`, `use proc_macros::{external, inline_macros, with_span}`, `use std::ptr`, `use core::ptr`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- External surface in this file is limited to `extern crate proc_macros`, `use proc_macros::{external, inline_macros, with_span}`, `use std::ptr`, `use core::ptr`.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.
- Expected behavior is tied to ``ptr_as_ptr``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 34 `//~` expectation marker(s) for `ptr_as_ptr`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

