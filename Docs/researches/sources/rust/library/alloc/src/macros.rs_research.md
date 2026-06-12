# Research: sources/rust/library/alloc/src/macros.rs

## Purpose

This file defines exported allocation-backed macros for `alloc`: `vec!` for vector construction and `format!` for string formatting. Both macros provide stable user syntax while routing implementation through internal alloc APIs and compiler/core formatting support.

## Important APIs/Data Structures

- `vec!` supports three forms: empty vector, repeated element `vec![elem; n]`, and list construction `vec![x, y, z]`.
- `format!` accepts token trees and returns a `String` built from `format_args!`.
- `vec!` is marked with `#[rustc_diagnostic_item = "vec_macro"]` and allows internal unstable APIs `rustc_attrs` and `liballoc_internals`.
- `format!` is marked with `#[rustc_diagnostic_item = "format_macro"]` and allows `hint_must_use` and `liballoc_internals`.

## Control Flow

For `vec!()` the expansion is `Vec::new()`.

For `vec![$elem; $n]` the expansion delegates to `crate::vec::from_elem($elem, $n)`, which handles cloning and the zero-length side-effect behavior described in the docs.

For `vec![$($x),+]`, the macro creates a `Box::new_uninit()`, writes the array `[$($x),+]` into it via `intrinsics::write_box_via_move`, then converts the initialized boxed array into a vector through `boxed::box_assume_init_into_vec_unsafe`. The comments emphasize that this must remain a call chain to preserve inference, temporary lifetimes, and stack behavior.

For `format!`, the expansion wraps `fmt::format(format_args!(...))` in `__export::must_use`, preserving the usual warning for ignored formatted strings.

## Dependencies

- `vec!` depends on `crate::vec::Vec`, `crate::vec::from_elem`, `crate::boxed::Box::new_uninit`, `crate::intrinsics::write_box_via_move`, and `crate::boxed::box_assume_init_into_vec_unsafe`.
- `format!` depends on `crate::__export::format_args`, `crate::__export::must_use`, and `crate::fmt::format`.
- `vec!` is gated by `not(no_global_oom_handling)` because it allocates.

## Integration Points

- These macros are exported from the `alloc` crate and re-exported through `std` for normal Rust use.
- `format!` connects compiler format-string checking to `alloc::fmt::format`.
- `vec!` connects user macro syntax to low-level boxed allocation and vector construction paths.
- The list-form `vec!` directly integrates with `intrinsics.rs`; changes to either file must preserve the same move and initialization semantics.

## Risks

- Wrapping `$x` in an unsafe block or introducing `let` bindings could change temporary lifetimes, coercions, or inference.
- The list-form `vec!` relies on an unsafe conversion helper being used in a locally sound way; misuse would risk reading uninitialized memory.
- `vec![expr; 0]` still evaluates and drops `expr`; documentation and implementation must keep this observable behavior.
- `format!` depends on `fmt::format` panicking only when a formatter implementation wrongly reports an error while writing to `String`.

## Test/Build Signals

- Macro expansion tests for `vec!` should cover empty, repeated, list, trailing-comma, coercion, rvalue-scope, and large-list debug-build behavior.
- `format!` doctests cover positional, named, captured, and basic interpolation.
- Build signals include successful macro export hygiene: all internal references use `$crate` and `__export` rather than ambient imports.
