# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/aarch64/mod.rs

## Purpose

Groups aarch64 NEON math intrinsics for FMA, rint, and square root.

## Important APIs/Data Structures

Submodules `fma`, `rounding`, and `sqrt`; re-exports `fma`, `fmaf`, `rint`, `rintf`, `sqrt`, `sqrtf`, and conditional f16 variants.

## Control Flow

No runtime algorithm; cfg-gated module exports make architecture implementations available to the global dispatcher.

## Dependencies

Depends on sibling aarch64 files and `f16_enabled`/`target_feature = "fp16"` for half precision.

## Integration Points

Imported by `arch/mod.rs` under aarch64/arm64ec plus NEON conditions.

## Risks

Export gating must align with instruction availability, especially fp16 functions.

## Test/Build Signals

Build target matrix for aarch64 with and without fp16 is the relevant signal.
