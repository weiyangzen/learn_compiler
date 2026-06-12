# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/wasm32/mod.rs

## Purpose

Groups wasm32 hardware intrinsics for absolute value, rounding, and square root.

## Important APIs/Data Structures

Re-exports `fabs`, `fabsf`, ceil/floor/rint/trunc functions, and `sqrt`, `sqrtf`.

## Control Flow

No runtime control flow; module exports map libm operations to wasm builtins when selected.

## Dependencies

Depends on sibling wasm32 files and `core::arch::wasm32` in rounding/sqrt.

## Integration Points

Imported by `arch/mod.rs` under `target_arch = "wasm32"` and `intrinsics_enabled`.

## Risks

The unstable intrinsic availability gate must be correct or non-wasm builds will fail.

## Test/Build Signals

Wasm32 build with intrinsics enabled and public wrapper tests are the relevant signals.
