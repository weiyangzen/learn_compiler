# Research: sources/rust/library/stdarch/crates/core_arch/src/wasm32/mod.rs

## Purpose

This file is the wasm32 architecture module root for `core_arch`. It wires together wasm-specific submodules, re-exports stable and unstable intrinsic groups, and defines scalar wasm instruction wrappers that are not part of the SIMD or memory submodules.

## Important APIs and Data Structures

- Submodules are `atomic`, `simd128`, `relaxed_simd`, and `memory`.
- Re-exports expose atomic wait/notify under `stdarch_wasm_atomic_wait`, SIMD128 under stable `wasm_simd`, relaxed SIMD under stable `stdarch_wasm_relaxed_simd`, and memory operations under stable `simd_wasm32`.
- `unreachable() -> !` emits an unconditional wasm trap by calling `crate::intrinsics::abort()` and is stable since Rust 1.37.0.
- Numeric wrappers `f32_ceil`, `f32_floor`, `f32_trunc`, `f32_nearest`, `f32_sqrt`, `f64_ceil`, `f64_floor`, `f64_trunc`, `f64_nearest`, and `f64_sqrt` map to corresponding `crate::intrinsics` floating operations and are unstable under `wasm_numeric_instr`.
- Numeric wrappers use `#[must_use]`, `#[inline]`, wasm instruction `doc(alias)`, and test-only `assert_instr` annotations.

## Control Flow

Module-level control flow is declarative: submodules are declared and publicly re-exported with stability attributes. Runtime control flow in this file is one-step delegation. `unreachable` calls abort and never returns. Each floating-point function accepts one scalar argument, calls the matching intrinsic such as `ceilf32`, `round_ties_even_f64`, or `sqrtf64`, and returns the result.

## Dependencies

This file depends on sibling modules `atomic`, `simd128`, `relaxed_simd`, and `memory`; compiler intrinsics for abort and scalar floating-point operations; Rust stability attributes; wasm instruction documentation links; and, under `cfg(test)`, `stdarch_test::assert_instr`.

## Integration Points

As the module root, this file defines the public shape of `core_arch::wasm32`. Downstream users access the re-exported submodule APIs and scalar wrappers through this namespace. The SIMD and relaxed SIMD exports depend on the public `v128` and vector conversion machinery defined in sibling modules, while memory and atomic exports make LLVM wasm memory operations available from the same architecture namespace.

## Risks

Feature gating and stability attributes must remain consistent with the APIs being re-exported; a mismatch could accidentally expose unstable operations or hide stable ones. The numeric wrappers rely on LLVM/codegen lowering the generic Rust intrinsics to exact wasm scalar instructions, which is why instruction assertions matter. Documentation contains repeated wording for truncation and nearest operations, so copy-paste errors in docs or aliases are a maintenance risk even though the code paths are simple.

## Test and Build Signals

Every function defined directly in this file has a `cfg_attr(test, assert_instr(...))` expectation for its wasm instruction. Submodule re-exports are checked indirectly by compiling the module and downstream tests. Build failures would likely come from missing sibling modules, incorrect stability attributes, unavailable compiler intrinsics, or wasm instruction assertion mismatches.
