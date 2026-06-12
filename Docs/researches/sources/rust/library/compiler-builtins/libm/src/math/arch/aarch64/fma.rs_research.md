# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/aarch64/fma.rs

## Purpose

Provides aarch64 NEON hardware fused multiply-add operations.

## Important APIs/Data Structures

`fmaf(f32, f32, f32) -> f32` and `fma(f64, f64, f64) -> f64` implemented with `fmadd` inline assembly.

## Control Flow

Each function places `x` in a vector register, executes `fmadd x, x, y, z`, and returns the modified register as the fused result.

## Dependencies

Depends on `core::arch::asm` and the parent module cfg requiring aarch64/arm64ec NEON.

## Integration Points

Selected by the public `fma` wrappers through `arch/mod.rs` when the target supports this path.

## Risks

Inline assembly register class and instruction suffixes must match type width; cfg gating must ensure `fmadd` availability.

## Test/Build Signals

Build signal is target-specific assembly compilation; correctness should match fused one-rounding semantics for f32/f64.
