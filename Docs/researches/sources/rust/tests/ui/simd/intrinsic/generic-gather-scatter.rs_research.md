# Research: sources/rust/tests/ui/simd/intrinsic/generic-gather-scatter.rs

## Purpose
`generic-gather-scatter.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `x4`, fn `main`. It is driven by //@ build-fail, //@ ignore-emscripten, and its inline markers indicate a compile-fail or diagnostic-shape signal with 4 diagnostic expectation(s).

## Important APIs and Data Structures
- line 14: `struct` `x4` declared as `struct x4<T>(pub [T; 4]);`
- line 16: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ build-fail`
- line 2: `//@ ignore-emscripten`
- line 7: `#![feature(repr_simd, core_intrinsics)]`
- line 8: `#![allow(non_camel_case_types)]`
- line 12: `#[repr(simd)]`
- line 13: `#[derive(Copy, Clone, PartialEq, Debug)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 4: `// Test that the simd_{gather,scatter} intrinsics produce ok-ish error`
- line 25: `let pointer = x.as_mut_ptr();`
- line 27: `unsafe { x4([pointer.offset(0), pointer.offset(2), pointer.offset(4), pointer.offset(6)]) };`

## Dependencies
- line 10: `use std::intrinsics::simd::{simd_gather, simd_scatter}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd/intrinsic` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/intrinsic/generic-gather-scatter.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 45 line(s); detected named item count: 2.
- Inline diagnostic expectations: 4 marker(s).
- Compiletest directives: //@ build-fail; //@ ignore-emscripten
- Attributes/features: #![feature(repr_simd, core_intrinsics)]; #![allow(non_camel_case_types)]; #[repr(simd)]; #[derive(Copy, Clone, PartialEq, Debug)]
- Representative diagnostics: line 31: `//~^ ERROR expected element type `i32` of second argument `x4<i32>` to be a pointer to the element type `f32`` | line 34: `//~^ ERROR expected mask element type to be an integer, found `f32`` | line 40: `//~^ ERROR expected element type `i32` of second argument `x4<i32>` to be a pointer to the element type `f32` of the first argument `x4<f32>`, found `i32` != `*mut f32`` | line 43: `//~^ ERROR expected mask element type to be an integer, found `f32``
- Source comments that document intent: line 4: `// Test that the simd_{gather,scatter} intrinsics produce ok-ish error` | line 5: `// messages when misused.` | line 31: `//~^ ERROR expected element type `i32` of second argument `x4<i32>` to be a pointer to the element type `f32`` | line 34: `//~^ ERROR expected mask element type to be an integer, found `f32``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
