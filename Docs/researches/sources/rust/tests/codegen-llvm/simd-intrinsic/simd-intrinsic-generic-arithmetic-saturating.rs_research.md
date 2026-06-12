# Research: sources/rust/tests/codegen-llvm/simd-intrinsic/simd-intrinsic-generic-arithmetic-saturating.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises generic SIMD intrinsic lowering for `arithmetic-saturating`. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `sadd_i8x2`, `sadd_i8x4`, `sadd_i8x8`, `sadd_i8x16`, `sadd_i8x32`; the file contains 160 FileCheck assertion lines centered on `@sadd_i8x2`, `<2 x i8> @llvm.sadd.sat.v2i8(<2 x i8> %{{x|0}}, <2 x i8> %{{y|1}})`, `@sadd_i8x4`, `<4 x i8> @llvm.sadd.sat.v4i8(<4 x i8> %{{x|0}}, <4 x i8> %{{y|1}})`.

## Important APIs/Data Structures
- Named functions: `sadd_i8x2`, `sadd_i8x4`, `sadd_i8x8`, `sadd_i8x16`, `sadd_i8x32`, `sadd_i8x64`, `sadd_i16x2`, `sadd_i16x4`, `sadd_i16x8`, `sadd_i16x16`, `sadd_i16x32`, `sadd_i32x2`, plus 68 more.
- Exported `#[no_mangle]` entry points: `sadd_i8x2`, `sadd_i8x4`, `sadd_i8x8`, `sadd_i8x16`, `sadd_i8x32`, `sadd_i8x64`, `sadd_i16x2`, `sadd_i16x4`, `sadd_i16x8`, `sadd_i16x16`, `sadd_i16x32`, `sadd_i32x2`, plus 68 more.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `simd_saturating_add`, `simd_saturating_sub`, `simd_types_indirect`, `llvm.sadd.sat.v2i8`, `llvm.sadd.sat.v4i8`, `llvm.sadd.sat.v8i8`, `llvm.sadd.sat.v16i8`, `llvm.sadd.sat.v32i8`, `llvm.sadd.sat.v64i8`, `llvm.sadd.sat.v2i16`, `llvm.sadd.sat.v4i16`, `llvm.sadd.sat.v8i16`, plus 72 more.

## Control Flow
Each public test function is intentionally thin: it accepts vector operands, calls one specific SIMD intrinsic, and returns the lowered value so FileCheck can inspect the direct LLVM intrinsic call or vector instruction shape.

## Dependencies
- Direct imports: `minisimd::*`, `std::intrinsics::simd::{simd_saturating_add, simd_saturating_sub}`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@sadd_i8x2`, `<2 x i8> @llvm.sadd.sat.v2i8(<2 x i8> %{{x|0}}, <2 x i8> %{{y|1}})`, `@sadd_i8x4`, `<4 x i8> @llvm.sadd.sat.v4i8(<4 x i8> %{{x|0}}, <4 x i8> %{{y|1}})`, `@sadd_i8x8`, `<8 x i8> @llvm.sadd.sat.v8i8(<8 x i8> %{{x|0}}, <8 x i8> %{{y|1}})`, `@sadd_i8x16`, `<16 x i8> @llvm.sadd.sat.v16i8(<16 x i8> %{{x|0}}, <16 x i8> %{{y|1}})`, plus 152 more.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 160 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
