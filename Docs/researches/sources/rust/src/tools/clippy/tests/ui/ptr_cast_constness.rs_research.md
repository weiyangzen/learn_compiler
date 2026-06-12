# Research: sources/rust/src/tools/clippy/tests/ui/ptr_cast_constness.rs
## Purpose
- This source is a focused Clippy UI coverage for `ptr_cast_constness`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 17 expects `ptr_cast_constness` near `let _: &mut T = std::mem::transmute(p as *mut T);`; line 19 expects `ptr_cast_constness` near `let _ = &mut *(p as *mut T);`; line 36 expects `ptr_cast_constness` near `let _ = *ptr_ptr as *mut u32;`; line 40 expects `ptr_cast_constness` near `let _ = ptr as *mut u32;`.

## Important APIs/Data Structures
- Primary lint surface: `ptr_cast_constness`.
- Suppressed helper lints: `transmute_ptr_to_ref`, `unnecessary_cast`, `missing_transmute_annotations`.
- Imports and external crates: `extern crate proc_macros`, `use proc_macros::{external, inline_macros}`, `use std::ptr`.
- Defined functions, types, constants, or macros include `ptr_to_ref`, `main`, `lifetime_to_static`, `_msrv_1_64`, `_msrv_1_65`, `null_pointers`, `issue14621`, `issue11317`.
- Important APIs and operations exercised include `std::mem::transmute`, `main`, `inline!`, `external!`, `lifetime_to_static`, `static`, `_msrv_1_64`, `_msrv_1_65`, `null_pointers`, `cast_mut`, `cast_const`, `issue14621`, `std::ptr::addr_of_mut!`, `issue11317`.

## Control Flow
- Builds raw-pointer, reference, cast, offset, and comparison expressions in small functions so lint expectations attach to the exact pointer operation.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Compiletest directives: `//@aux-build:proc_macros.rs`.
- Rust dependencies are visible through imports: `extern crate proc_macros`, `use proc_macros::{external, inline_macros}`, `use std::ptr`.
- Depends on the local Clippy UI `proc_macros` auxiliary crate for expansion-span scenarios.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- Uses UI auxiliary build directive `//@aux-build:proc_macros.rs` to make helper macros or crates available during the test.
- External surface in this file is limited to `extern crate proc_macros`, `use proc_macros::{external, inline_macros}`, `use std::ptr`.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Unsafe or low-level operations are present only to expose lint behavior; semantic cleanup can invalidate the test intent.
- Expected behavior is tied to ``ptr_cast_constness``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 15 `//~` expectation marker(s) for `ptr_cast_constness`.
- UI directives present: `//@aux-build:proc_macros.rs`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

