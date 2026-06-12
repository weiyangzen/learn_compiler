# Research: sources/rust/tests/codegen-llvm/simd/aggregate-simd.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD representation, layout, ABI, and optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `simd_aggregate_pot`, `simd_aggregate_npot`, `packed_simd_aggregate_pot`, `packed_simd_aggregate_npot`, `transparent_simd_aggregate`; the file contains 27 FileCheck assertion lines centered on `simd_aggregate_pot`, `simd_aggregate_npot`, `packed_simd_aggregate_pot`, `packed_simd_aggregate_npot`.

## Important APIs/Data Structures
- Named functions: `simd_aggregate_pot`, `simd_aggregate_npot`, `packed_simd_aggregate_pot`, `packed_simd_aggregate_npot`, `transparent_simd_aggregate`.
- Exported `#[no_mangle]` entry points: `simd_aggregate_pot`, `simd_aggregate_npot`, `packed_simd_aggregate_pot`, `packed_simd_aggregate_npot`, `transparent_simd_aggregate`.
- Types, aliases, traits, or unions defined locally: `Transparent`.
- Intrinsic or LLVM names referenced: `simd_add`, `simd_extract`, `simd_aggregate_pot`, `simd_aggregate_npot`, `llvm.memcpy.p0.p0.i64`.

## Control Flow
The file exposes focused entry points through `simd_aggregate_pot`, `simd_aggregate_npot`, `packed_simd_aggregate_pot`, `packed_simd_aggregate_npot`, `transparent_simd_aggregate`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `core::intrinsics::simd::{simd_add, simd_extract}`, `minisimd::*`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `simd_aggregate_pot`, `simd_aggregate_npot`, `packed_simd_aggregate_pot`, `packed_simd_aggregate_npot`, `void @llvm.memcpy.p0.p0.i64(ptr align 4 %a, ptr align 4 %x, i64 28, i1 false)`, `void @llvm.memcpy.p0.p0.i64(ptr align 4 %b, ptr align 4 %y, i64 28, i1 false)`, `transparent_simd_aggregate`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C opt-level=3 -C no-prepopulate-passes`; `only-64bit`. Nightly features enabled: `core_intrinsics`, `repr_simd`. FileCheck signal: 27 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
