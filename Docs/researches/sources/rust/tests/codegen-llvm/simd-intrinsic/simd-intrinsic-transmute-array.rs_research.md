# Research: sources/rust/tests/codegen-llvm/simd-intrinsic/simd-intrinsic-transmute-array.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD transmute-array intrinsic ABI coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `array_align`, `vector_align`, `build_array_s`, `build_array_transmute_s`, `build_array_t`; the file contains 12 FileCheck assertion lines centered on `@array_align(`, `CHECK: ret [[USIZE:i[0-9]+]] [[ARRAY_ALIGN:[0-9]+]]`, `@vector_align(`, `CHECK: ret [[USIZE]] [[VECTOR_ALIGN:[0-9]+]]`.

## Important APIs/Data Structures
- Named functions: `array_align`, `vector_align`, `build_array_s`, `build_array_transmute_s`, `build_array_t`, `build_array_transmute_t`.
- Exported `#[no_mangle]` entry points: `array_align`, `vector_align`, `build_array_s`, `build_array_transmute_s`, `build_array_t`, `build_array_transmute_t`.
- Types, aliases, traits, or unions defined locally: `S`, `T`.
- Intrinsic or LLVM names referenced: `llvm.memcpy`.

## Control Flow
Each public test function is intentionally thin: it accepts vector operands, calls one specific SIMD intrinsic, and returns the lowered value so FileCheck can inspect the direct LLVM intrinsic call or vector instruction shape.

## Dependencies
- Direct imports: `minisimd::*`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support; Windows/MSVC target-specific LLVM lowering.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@array_align(`, `CHECK: ret [[USIZE:i[0-9]+]] [[ARRAY_ALIGN:[0-9]+]]`, `@vector_align(`, `CHECK: ret [[USIZE]] [[VECTOR_ALIGN:[0-9]+]]`, `@build_array_s`, `void @llvm.memcpy.{{.+}}({{.*}} align [[VECTOR_ALIGN]] {{.*}} align [[ARRAY_ALIGN]] {{.*}}, [[USIZE]] 16, i1 false)`, `@build_array_transmute_s`, `@build_array_t`, plus 1 more.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`; `ignore-i686-pc-windows-msvc`; `ignore-i686-pc-windows-gnu`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 12 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
