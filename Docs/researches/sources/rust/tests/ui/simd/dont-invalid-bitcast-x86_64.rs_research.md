# Research: sources/rust/tests/ui/simd/dont-invalid-bitcast-x86_64.rs

## Purpose
`dont-invalid-bitcast-x86_64.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `fast_round_sse`. It is driven by //@ build-pass, //@ compile-flags: -Copt-level=3, //@ only-x86_64, // ignore-tidy-linelength, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 16: `fn` `fast_round_sse` declared as `pub unsafe fn fast_round_sse(i: f32x8) -> f32x8 {`

Directive and attribute surface:
- line 1: `//@ build-pass`
- line 2: `//@ compile-flags: -Copt-level=3`
- line 3: `//@ only-x86_64`
- line 4: `// ignore-tidy-linelength`
- line 10: `#![crate_type = "rlib"]`
- line 11: `#![feature(portable_simd)]`
- line 15: `#[target_feature(enable = "sse4.1")]`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- line 17: `let a = i.to_array();`
- line 19: `unsafe { std::mem::transmute::<[f32; 8], [[f32; 4]; 2]>(a) };`
- line 21: `let low = f32x4::from(_mm_round_ps::<{_MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC}>(f32x4::from_array(low).into()));`
- line 22: `let high = f32x4::from(_mm_round_ps::<{_MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC}>(f32x4::from_array(high).into()));`
- line 25: `unsafe { std::mem::transmute::<[[f32; 4]; 2], [f32; 8]>([low.to_array(), high.to_array()]) };`

## Dependencies
- line 12: `use std::simd::*`
- line 13: `use std::arch::x86_64::*`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/dont-invalid-bitcast-x86_64.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `transmute`, `feature`, `repr(simd)`, `target_feature`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 27 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ build-pass; //@ compile-flags: -Copt-level=3; //@ only-x86_64; // ignore-tidy-linelength
- Attributes/features: #![crate_type = "rlib"]; #![feature(portable_simd)]; #[target_feature(enable = "sse4.1")]
- Source comments that document intent: line 4: `// ignore-tidy-linelength` | line 6: `// regression test for https://github.com/rust-lang/rust/issues/110707` | line 7: `// in --release we were optimizing to invalid bitcasts, due to a combination of MIR inlining and` | line 8: `// mostly bad repr(simd) lowering which prevented even basic splats from working`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
