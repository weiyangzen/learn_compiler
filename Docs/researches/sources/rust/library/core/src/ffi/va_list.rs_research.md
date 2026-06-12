# Research: sources/rust/library/core/src/ffi/va_list.rs

## Purpose

This file implements Rust's unstable representation of C `va_list` for c-variadic functions. It provides an ABI-compatible `VaList<'a>` type, controlled argument extraction through `VaArgSafe`, and compiler/Miri hooks for `va_copy`, `va_arg`, and `va_end`.

## Important APIs and Data Structures

- Target-specific `VaListInner` structs model known C ABI forms: AArch64, PowerPC, s390x, x86_64 System V, Xtensa, Hexagon musl, and an opaque-pointer fallback.
- `#[repr(transparent)] #[lang = "va_list"] pub struct VaList<'a>` wraps `VaListInner` and a covariant lifetime marker.
- `VaList::duplicate` is an internal helper used by the `va_copy` intrinsic implementation.
- `Clone for VaList` calls the `va_copy` intrinsic to create an independent cursor.
- `Drop for VaList` calls `va_end`, mainly as a Miri UB-checking hook.
- `sealed::Sealed` prevents external implementations of `VaArgSafe`.
- `unsafe trait VaArgSafe: Copy + sealed::Sealed` marks types legal for `next_arg`.
- `VaList::next_arg<T: VaArgSafe>` is the unsafe extraction API and calls the `va_arg` intrinsic.

## Control Flow

At compile time, `cfg_select!` chooses one `VaListInner` layout that matches the target C ABI. At runtime, `Clone` delegates copying to the intrinsic rather than relying on plain `Copy`, and `Drop` delegates cleanup to `va_end`. Reading an argument flows through `next_arg`, which relies entirely on the caller's safety proof and intrinsic lowering.

The allowed `VaArgSafe` implementations are also compile-time conditional. Small integer and `f32` implementations are omitted on platforms where C default argument promotion means the actual variadic ABI type differs. A const block checks that important `core::ffi` aliases implement `VaArgSafe` on the current target.

## Dependencies

The file depends on `crate::intrinsics::{va_arg, va_copy, va_end}`, `crate::ffi::c_void` for most targets, `crate::fmt`, `crate::marker::PhantomCovariantLifetime`, and target cfg information. It also depends on compiler support for lang items and `#[rustc_pass_indirectly_in_non_rustic_abis]`.

## Integration Points

`VaList` and `VaArgSafe` are re-exported from `core::ffi::mod.rs` under the `c_variadic` feature. The compiler creates `VaList` values for `unsafe extern "C" fn(..., ap: ...)` functions and recognizes the `va_list` and `va_arg_safe` lang items. ABI correctness also integrates with `compiler/rustc_ty_utils/src/abi.rs`, noted by the final const check for indirect passing.

## Risks

ABI layout drift is the largest risk. Each `VaListInner` must match Clang and the target's C ABI, including array-to-pointer decay for single-element-array `va_list` forms. `next_arg` is unsafe because reading past the end, reading the wrong promoted type, or reading an incompatible pointer/integer type is undefined behavior. Assuming `VaList` is `Copy` would be unsound for future targets where `va_copy` is not a memcpy-like operation.

## Test and Build Signals

Build signals include target-specific compilation of the selected `VaListInner`, the `VaArgSafe` const checks for core aliases, and compiler ABI assertions around `rustc_pass_indirectly_in_non_rustic_abis`. Runtime and interpreter signals come from c-variadic tests and Miri checks that observe `va_copy`, `va_arg`, and `va_end` misuse.
