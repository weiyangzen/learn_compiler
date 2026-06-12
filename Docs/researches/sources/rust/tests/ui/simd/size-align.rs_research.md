# Research: sources/rust/tests/ui/simd/size-align.rs

## Purpose
`size-align.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `check`, struct `U8`, struct `I16`, struct `F32`, struct `Usize`, struct `Isize`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `fn` `check` declared as `fn check<T>() {`
- line 19: `struct` `U8` declared as `struct U8<const N: usize>([u8; N]);`
- line 22: `struct` `I16` declared as `struct I16<const N: usize>([i16; N]);`
- line 25: `struct` `F32` declared as `struct F32<const N: usize>([f32; N]);`
- line 28: `struct` `Usize` declared as `struct Usize<const N: usize>([usize; N]);`
- line 31: `struct` `Isize` declared as `struct Isize<const N: usize>([isize; N]);`
- line 33: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 2: `#![allow(deprecated)]`
- line 5: `#![feature(repr_simd)]`
- line 6: `#![allow(non_camel_case_types)]`
- line 18: `#[repr(simd)]`
- line 21: `#[repr(simd)]`
- line 24: `#[repr(simd)]`
- line 27: `#[repr(simd)]`
- line 30: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 10: `/// `T` should satisfy `size_of T (mod align_of T) === 0` to be stored at `Vec<T>` properly`
- line 13: `assert_eq!(mem::size_of::<T>() % mem::align_of::<T>(), 0);`
- line 14: `assert_eq!(mem::size_of::<T>() % mem::align_of::<T>(), 0);`
- line 15: `assert_eq!(mem::size_of::<T>() % mem::align_of::<T>(), 0);`

## Dependencies
- line 8: `use std::mem`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/size-align.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `repr(simd)`, `simd`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 53 line(s); detected named item count: 7.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![allow(deprecated)]; #![feature(repr_simd)]; #![allow(non_camel_case_types)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]
- Source comments that document intent: line 10: `/// `T` should satisfy `size_of T (mod align_of T) === 0` to be stored at `Vec<T>` properly` | line 11: `/// Please consult the issue #20460`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
