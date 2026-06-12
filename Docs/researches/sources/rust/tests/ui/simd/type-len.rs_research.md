# Research: sources/rust/tests/ui/simd/type-len.rs

## Purpose
`type-len.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `empty`, struct `empty2`, struct `pow2`, struct `i64f64`, struct `Foo`, struct `FooV`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 7 diagnostic expectation(s).

## Important APIs and Data Structures
- line 5: `struct` `empty` declared as `struct empty; //~ ERROR SIMD vector cannot be empty`
- line 8: `struct` `empty2` declared as `struct empty2([f32; 0]); //~ ERROR SIMD vector cannot be empty`
- line 11: `struct` `pow2` declared as `struct pow2([f32; 7]);`
- line 14: `struct` `i64f64` declared as `struct i64f64(i64, f64); //~ ERROR SIMD vector's only field must be an array`
- line 16: `struct` `Foo` declared as `struct Foo;`
- line 19: `struct` `FooV` declared as `struct FooV(Foo, Foo); //~ ERROR SIMD vector's only field must be an array`
- line 22: `struct` `FooV2` declared as `struct FooV2([Foo; 2]); //~ ERROR SIMD vector element type should be a primitive scalar (integer/float/pointer) type`
- line 25: `struct` `TooBig` declared as `struct TooBig([f32; 65536]); //~ ERROR SIMD vector cannot have more than 32768 elements`
- line 28: `struct` `JustRight` declared as `struct JustRight([u128; 32768]);`
- line 31: `struct` `RGBA` declared as `struct RGBA { //~ ERROR SIMD vector's only field must be an array`
- line 38: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `#![feature(repr_simd)]`
- line 2: `#![allow(non_camel_case_types)]`
- line 4: `#[repr(simd)]`
- line 7: `#[repr(simd)]`
- line 10: `#[repr(simd)]`
- line 13: `#[repr(simd)]`
- line 18: `#[repr(simd)]`
- line 21: `#[repr(simd)]`
- line 24: `#[repr(simd)]`
- line 27: `#[repr(simd)]`
- line 30: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/type-len.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 11.
- Inline diagnostic expectations: 7 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(repr_simd)]; #![allow(non_camel_case_types)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]; #[repr(simd)]
- Representative diagnostics: line 5: `//~ ERROR SIMD vector cannot be empty` | line 8: `//~ ERROR SIMD vector cannot be empty` | line 14: `//~ ERROR SIMD vector's only field must be an array` | line 19: `//~ ERROR SIMD vector's only field must be an array` | line 22: `//~ ERROR SIMD vector element type should be a primitive scalar (integer/float/pointer) type`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
