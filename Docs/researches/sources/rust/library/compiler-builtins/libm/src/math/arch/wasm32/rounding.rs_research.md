# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/wasm32/rounding.rs

## Purpose

Maps wasm32 float rounding instructions into libm routines.

## Important APIs/Data Structures

`ceilf`, `ceil`, `floorf`, `floor`, `rintf`, `rint`, `truncf`, and `trunc` call `core::arch::wasm32` intrinsics.

## Control Flow

Each wrapper is a direct one-instruction-style call to the matching wasm operation, with `nearest` used for rint.

## Dependencies

Depends on `core::arch::wasm32` intrinsic availability.

## Integration Points

Selected by public rounding/trunc wrappers through wasm32 arch dispatch.

## Risks

Semantic alignment of wasm `nearest` with Rust/libm rint expectations and NaN/signed-zero behavior is important.

## Test/Build Signals

Build on wasm32 with intrinsics plus rounding wrapper tests are the primary signals.
