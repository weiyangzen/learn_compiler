# Research: sources/rust/tests/codegen-llvm/simd/packed-simd.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD representation, layout, ABI, and optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `square_packed_full`, `square_packed`; the file contains 16 FileCheck assertion lines centered on `square_packed_full`, `CHECK-NEXT: ret void`, `square_packed`.

## Important APIs/Data Structures
- Named functions: `load`, `square_packed_full`, `square_packed`.
- Exported `#[no_mangle]` entry points: `square_packed_full`, `square_packed`.
- Types, aliases, traits, or unions defined locally: `with`, `as`.
- Intrinsic or LLVM names referenced: `simd_mul`.

## Control Flow
The file exposes focused entry points through `square_packed_full`, `square_packed`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `core::intrinsics::simd as intrinsics`, `core::{mem, ptr}`, `minisimd::{PackedSimd, Simd as FullSimd}`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `square_packed_full`, `CHECK-NEXT: ret void`, `square_packed`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `revisions:opt3 noopt`; `only-x86_64`; `[opt3] compile-flags: -Copt-level=3`; `[noopt] compile-flags: -Cno-prepopulate-passes`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 16 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
