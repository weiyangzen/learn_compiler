# Research: sources/rust/src/tools/miri/tests/pass/intrinsics/portable-simd.rs

## Purpose
Exercises broad portable SIMD behavior in Miri, covering vector arithmetic, masks, reductions, casts, and intrinsic-backed lane operations. The source is 1124 line(s) long and contains 307 assertion site(s), 39 unsafe marker(s), 7 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `simd_shuffle_const_generic`, `simd_ops_f16`, `simd_ops_f32`, `simd_ops_f64`, `simd_ops_f128`, `simd_ops_i32`, `simd_mask`, `simd_cast`, `simd_swizzle`, `simd_gather_scatter`, and 6 more. structs: `PackedSimd`. type aliases: `f16x2`, `f16x4`, `f16x8`, `f128x2`, `f128x4`. statics/constants: `unsafe`. impl blocks: `Clone for PackedSimd<T, N>`, `PartialEq for PackedSimd<T, N>`, `Debug for PackedSimd<T, N>`, `PackedSimd<T, N>`. The notable runtime/API surface is unstable intrinsic imports; SIMD intrinsic calls; portable SIMD API; portable SIMD vector types; raw pointer helpers; raw address-of macro; mutable raw address-of macro; transmutation; vector allocation; SIMD representation. Important call sites or helper names include `feature`, `allow`, `repr`, `derive`, `clone`, `eq`, `into_array`, `fmt`, `splat`, `Self`, `from_array`, `transmute_copy`, `simd_ops_f16`, `simd_neg`, `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, and 101 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 307 assertion site(s) encode the expected result; 39 unsafe marker(s) isolate operations that Miri must validate; 7 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::fmt::{self, Debug, Formatter}`, `std::intrinsics::simd as intrinsics`, `std::ptr`, `std::simd::StdFloat`, `std::simd::prelude::*`. attributes: `allow(incomplete_features, internal_features, non_camel_case_types)`, `repr(simd, packed)`, `derive(Copy)`, `rustc_intrinsic`, `rustc_nounwind`, `allow(non_camel_case_types)`, `derive(Copy, Clone)`, `repr(simd)`. test directives: `compile-flags: -Zmiri-strict-provenance`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri intrinsic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It connects rustc intrinsic lowering to the corresponding Miri intrinsic implementation. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; SIMD behavior can vary with lane type, lane count, target-feature gates, and intrinsic lowering; layout and initialization assumptions must continue to match Rust validity rules; packed fields must not accidentally be converted into unaligned references; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
