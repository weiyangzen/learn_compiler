# Research: sources/rust/tests/ui/simd/dont-invalid-bitcast-masks.rs

## Purpose
`dont-invalid-bitcast-masks.rs` is a Rust compiler UI test for SIMD type, intrinsic, and layout validation. Rust UI coverage for SIMD representation, monomorphization, intrinsics, lane limits, masks, casts, target features, and vector layout rules. Its visible test surface includes fn `mask_to_array`. It is driven by //@ build-pass, //@ compile-flags: -Copt-level=3, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 12: `fn` `mask_to_array` declared as `pub unsafe fn mask_to_array(mask: u8) -> [i32; 8] {`

Directive and attribute surface:
- line 1: `//@ build-pass`
- line 2: `//@ compile-flags: -Copt-level=3`
- line 7: `#![crate_type = "rlib"]`
- line 8: `#![feature(portable_simd)]`

## Control Flow
The file is declaration-centered. Compiletest applies directives, rustc processes item definitions and obligations, and the result is determined by successful type checking or by matching the annotated diagnostics rather than by a long runtime path.

Compiler-sensitive statements and calls:
- line 15: `output.copy_from_slice(&m.to_simd().cast::<i32>().to_array());`

## Dependencies
- line 9: `use std::simd::*`
- line 10: `use std::simd::num::*`
- Compile flags are semantic inputs and may control target features, crate type, optimization, edition, or diagnostic modes.
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/simd` and contributes to the `simd` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/simd/dont-invalid-bitcast-masks.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `repr(simd)`, `simd`.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.
- SIMD coverage is sensitive to vector lane rules, target support, ABI layout, and intrinsic signatures.

## Test and Build Signals
- Source size: 17 line(s); detected named item count: 1.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ build-pass; //@ compile-flags: -Copt-level=3
- Attributes/features: #![crate_type = "rlib"]; #![feature(portable_simd)]
- Source comments that document intent: line 4: `// regression test for https://github.com/rust-lang/rust/issues/110722` | line 5: `// in --release we were optimizing to invalid bitcasts, due to a combination of MIR inlining and` | line 6: `// mostly bad repr(simd) lowering which prevented even basic splats from working`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
