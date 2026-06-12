# Research: sources/rust/tests/codegen-llvm/simd-intrinsic/simd-intrinsic-generic-masked-store.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises generic SIMD intrinsic lowering for `masked-store`. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `store_f32x2`, `store_f32x2_aligned`, `store_f32x2_unaligned`, `store_f32x2_unsigned`, `store_pf32x4`; the file contains 15 FileCheck assertion lines centered on `@store_f32x2`, `@store_f32x2_aligned`, `@store_f32x2_unaligned`, `@store_f32x2_unsigned`.

## Important APIs/Data Structures
- Named functions: `store_f32x2`, `store_f32x2_aligned`, `store_f32x2_unaligned`, `store_f32x2_unsigned`, `store_pf32x4`.
- Exported `#[no_mangle]` entry points: `store_f32x2`, `store_f32x2_aligned`, `store_f32x2_unaligned`, `store_f32x2_unsigned`, `store_pf32x4`.
- Types, aliases, traits, or unions defined locally: `Vec2`, `Vec4`.
- Intrinsic or LLVM names referenced: `simd_masked_store`, `llvm.masked.store.v2f32.p0`, `llvm.masked.store.v4p0.p0`, `std::intrinsics::simd::`.

## Control Flow
Each public test function is intentionally thin: it accepts vector operands, calls one specific SIMD intrinsic, and returns the lowered value so FileCheck can inspect the direct LLVM intrinsic call or vector instruction shape.

## Dependencies
- Direct imports: `minisimd::*`, `std::intrinsics::simd::{SimdAlign, simd_masked_store}`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@store_f32x2`, `@store_f32x2_aligned`, `@store_f32x2_unaligned`, `@store_f32x2_unsigned`, `@store_pf32x4`.

## Risks
LLVM-version-specific spellings must stay synchronized with upstream intrinsic signatures; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`; `revisions: LLVM21 LLVM22`; `[LLVM22] min-llvm-version: 22`; `[LLVM21] max-llvm-major-version: 21`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 15 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
