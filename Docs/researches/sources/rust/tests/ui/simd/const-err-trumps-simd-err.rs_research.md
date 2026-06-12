# Research: sources/rust/tests/ui/simd/const-err-trumps-simd-err.rs

## Purpose
`const-err-trumps-simd-err.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `int8x4_t`, fn `get_elem`, fn `main`. It is driven by //@build-fail, //@ dont-require-annotations: NOTE, //@ ignore-parallel-frontend post-monomorphization errors, and its inline markers indicate a compile-fail or diagnostic-shape signal with 1 diagnostic expectation(s).

## Important APIs and Data Structures
- line 14: `struct` `int8x4_t` declared as `struct int8x4_t([u8; 4]);`
- line 16: `fn` `get_elem` declared as `fn get_elem<const LANE: u32>(a: int8x4_t) -> u8 {`
- line 22: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@build-fail`
- line 2: `//@ dont-require-annotations: NOTE`
- line 3: `//@ ignore-parallel-frontend post-monomorphization errors`
- line 7: `#![feature(core_intrinsics)]`
- line 8: `#![feature(repr_simd)]`
- line 12: `#[repr(simd)]`
- line 13: `#[allow(non_camel_case_types)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 17: `const { assert!(LANE < 4); } // the error should be here...`

## Dependencies
- line 10: `use std::intrinsics::simd::*`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/const-err-trumps-simd-err.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 24 line(s); detected named item count: 3.
- Inline diagnostic expectations: 1 marker(s).
- Compiletest directives: //@build-fail; //@ dont-require-annotations: NOTE; //@ ignore-parallel-frontend post-monomorphization errors
- Attributes/features: #![feature(core_intrinsics)]; #![feature(repr_simd)]; #[repr(simd)]; #[allow(non_camel_case_types)]
- Representative diagnostics: line 18: `//~^ ERROR assertion failed`
- Source comments that document intent: line 4: `//! Make sure that monomorphization-time const errors from `static_assert` take priority over the` | line 5: `//! error from simd_extract. Basically this checks that if a const fails to evaluate in some` | line 6: `//! function, we don't bother codegen'ing the function.` | line 18: `//~^ ERROR assertion failed`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
