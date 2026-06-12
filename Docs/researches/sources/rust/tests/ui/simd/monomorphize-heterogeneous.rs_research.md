# Research: sources/rust/tests/ui/simd/monomorphize-heterogeneous.rs

## Purpose
`monomorphize-heterogeneous.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes struct `I64F64`, struct `I64x4F64x0`, static `X`, fn `main`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 4: `struct` `I64F64` declared as `struct I64F64(i64, f64);`
- line 8: `struct` `I64x4F64x0` declared as `struct I64x4F64x0([i64; 4], [f64; 0]);`
- line 11: `static` `X` declared as `static X: I64F64 = I64F64(1, 2.0);`
- line 13: `fn` `main` declared as `fn main() {}`

Directive and attribute surface:
- line 1: `#![feature(repr_simd)]`
- line 3: `#[repr(simd)]`
- line 7: `#[repr(simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/monomorphize-heterogeneous.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `repr(simd)`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 13 line(s); detected named item count: 4.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![feature(repr_simd)]; #[repr(simd)]; #[repr(simd)]
- Representative diagnostics: line 5: `//~^ ERROR SIMD vector's only field must be an array` | line 9: `//~^ ERROR SIMD vector cannot have multiple fields`
- Source comments that document intent: line 5: `//~^ ERROR SIMD vector's only field must be an array` | line 9: `//~^ ERROR SIMD vector cannot have multiple fields`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
