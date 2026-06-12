# Research: sources/rust/compiler/rustc_codegen_cranelift/src/compiler_builtins.rs

## Purpose
This file declares compiler-builtins and selected libc/allocator functions for JIT symbol registration, and defines the Cranelift type used for F128 comparison results. It keeps cg_clif's runtime helper expectations aligned with compiler-builtins ABI choices.

## Important APIs and Data Structures
- `CMP_RESULT_TY` is target-dependent: AArch64 uses `I32`, while other 32/64-bit targets use pointer-width integer types.
- `builtin_functions!` declares unsafe extern functions under `feature = "jit"` and generates `register_functions_for_jit`.
- The registered functions cover 128-bit integer arithmetic, int/float conversions, F16/F128 conversions, F128 arithmetic/comparison, libm operations, float intrinsics, and allocator functions.

## Control Flow
At compile time, conditional compilation selects comparison result types and platform-specific extern declarations. In JIT builds, `register_functions_for_jit` iterates the declared symbol list and inserts raw function addresses into the `JITBuilder`.

## Dependencies
The file depends on Cranelift `Type` constants, Rust FFI types, compiler-builtins naming conventions, libm/libc symbols, allocator symbols, and `cranelift_jit` when JIT is enabled.

## Integration Points
`codegen_f16_f128.rs` imports `CMP_RESULT_TY` for F128 comparison libcalls. `cast.rs`, `codegen_i128.rs`, and numeric/intrinsic code emit calls to many of these symbols. JIT mode requires the generated registration function so emitted libcalls resolve at runtime.

## Risks
The symbol set must match compiler-builtins availability on each target. Conditional omissions for Windows GNU and F16/F128 support reflect known platform gaps. ABI mismatches in extern declarations can crash JIT execution. Allocator symbol registration is included to avoid mixed allocator resolution with newer glibc.

## Test/Build Signals
JIT runs that exercise 128-bit math, F16/F128 operations, libm intrinsics, and allocation are the main validation signal. Link or JIT symbol resolution failures identify missing declarations or platform availability mismatches.
