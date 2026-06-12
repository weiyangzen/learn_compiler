# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/mod.rs

## Purpose

Central architecture-dispatch module for hardware or target-specific math routines.

## Important APIs/Data Structures

Cfg-gated re-exports for wasm32 intrinsics, x86 SSE2/FMA, aarch64 NEON, and required i586 no-SSE2 paths.

## Control Flow

Compile-time cfgs choose exactly which submodule is visible; optional `feature = "arch"` controls performance paths while `x86_no_sse2` paths remain available for correctness.

## Dependencies

Depends on sibling architecture modules and the `cfg_if!` macro.

## Integration Points

Public math wrappers use `select_implementation!` names that resolve through this module.

## Risks

Incorrect cfg order can expose instructions on unsupported targets or hide required x87 fixes.

## Test/Build Signals

Cross-target builds with `arch`, wasm intrinsics, SSE2, aarch64 NEON/fp16, and i586 no-SSE2 are the primary signals.
