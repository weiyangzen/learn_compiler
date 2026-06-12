# Research: sources/rust/tests/ui/simd/libm_no_std_cant_float.rs

## Purpose
`libm_no_std_cant_float.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `guarantee_no_std_nolibm_calls`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 6 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `fn` `guarantee_no_std_nolibm_calls` declared as `fn guarantee_no_std_nolibm_calls() -> f32x4 {`

Directive and attribute surface:
- line 1: `#![crate_type = "rlib"]`
- line 2: `#![no_std]`
- line 3: `#![feature(portable_simd)]`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- line 15: `let _xc = x.ceil(); //~ ERROR E0599`
- line 16: `let _xf = x.floor(); //~ ERROR E0599`
- line 17: `let _xr = x.round(); //~ ERROR E0599`
- line 18: `let _xt = x.trunc(); //~ ERROR E0599`
- line 19: `let _xfma = x.mul_add(x, x); //~ ERROR E0599`
- line 20: `let _xsqrt = x.sqrt(); //~ ERROR E0599`
- line 21: `x2.abs() * x2`

## Dependencies
- line 4: `use core::simd::f32x4`
- line 5: `use core::simd::num::SimdFloat`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/libm_no_std_cant_float.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `feature`, `simd`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 22 line(s); detected named item count: 1.
- Inline diagnostic expectations: 6 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #![crate_type = "rlib"]; #![no_std]; #![feature(portable_simd)]
- Representative diagnostics: line 15: `//~ ERROR E0599` | line 16: `//~ ERROR E0599` | line 17: `//~ ERROR E0599` | line 18: `//~ ERROR E0599` | line 19: `//~ ERROR E0599`
- Source comments that document intent: line 7: `// For SIMD float ops, the LLIR version which is used to implement the portable` | line 8: `// forms of them may become calls to math.h AKA libm. So, we can't guarantee` | line 9: `// we can compile them for #![no_std] crates.` | line 10: `// Someday we may solve this.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
