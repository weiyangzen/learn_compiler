# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/wasm32/sqrt.rs

## Purpose

Maps wasm32 square-root instructions into libm routines.

## Important APIs/Data Structures

`sqrtf(f32)` and `sqrt(f64)` call `f32_sqrt` and `f64_sqrt`.

## Control Flow

Each function directly invokes the matching wasm intrinsic and returns the result.

## Dependencies

Depends on `core::arch::wasm32`.

## Integration Points

Selected by public sqrt wrappers and any internal callers using arch sqrt on wasm32.

## Risks

Intrinsic NaN/negative-zero behavior must match libm expectations.

## Test/Build Signals

Wasm32 intrinsics build and sqrt/hypot tests are the useful signals.
