# Research: sources/rust/tests/codegen-llvm/scalable-vectors/simple.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises AArch64 SVE scalable-vector ABI, intrinsic lowering, and debug-info coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `pass_as_ref`, `test`; the file contains 4 FileCheck assertion lines centered on `<vscale x 4 x i32> @pass_as_ref(ptr {{.*}}align 16{{.*}} %a, <vscale x`.

## Important APIs/Data Structures
- Named functions: `svdup_n_s32`, `_svdup_n_s32`, `svxar_n_s32`, `_svxar_n_s32`, `pass_as_ref`, `test`.
- Exported `#[no_mangle]` entry points: `pass_as_ref`, `test`.
- Types, aliases, traits, or unions defined locally: `svint32_t`.
- Intrinsic or LLVM names referenced: `simd_ffi`, `llvm.aarch64.sve.dup.x.nxv4i32`, `llvm.aarch64.sve.xar.nxv4i32`.

## Control Flow
The tests construct SVE-compatible wrapper values, pass them through exported functions, and rely on `target_feature` plus FileCheck labels to verify scalable-vector argument, return, tuple, or debug-info handling.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; AArch64 target support; AArch64 SVE target features and LLVM scalable-vector types.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `<vscale x 4 x i32> @pass_as_ref(ptr {{.*}}align 16{{.*}} %a, <vscale x 4 x i32> %b)`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `edition: 2021`; `only-aarch64`. Nightly features enabled: `simd_ffi`, `rustc_attrs`, `link_llvm_intrinsics`. FileCheck signal: 4 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
