# Research: sources/rust/tests/ui/simd/libm_std_can_float.rs

## Purpose
`libm_std_can_float.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `main`. It is driven by //@ run-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 13: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- line 1: `//@ run-pass`
- line 4: `#![feature(portable_simd)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 16: `let _xc = x.ceil();`
- line 17: `let _xf = x.floor();`
- line 18: `let _xr = x.round();`
- line 19: `let _xt = x.trunc();`
- line 20: `let _xfma = x.mul_add(x, x);`
- line 21: `let _xsqrt = x.sqrt();`
- line 22: `let _ = x2.abs() * x2;`

## Dependencies
- line 5: `use std::simd::f32x4`
- line 6: `use std::simd::{num::SimdFloat, StdFloat}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/libm_std_can_float.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `simd`.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 23 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ run-pass
- Attributes/features: #![feature(portable_simd)]
- Source comments that document intent: line 3: `// This is the converse of the other libm test.` | line 8: `// For SIMD float ops, the LLIR version which is used to implement the portable` | line 9: `// forms of them may become calls to math.h AKA libm. So, we can't guarantee` | line 10: `// we can compile them for #![no_std] crates.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
