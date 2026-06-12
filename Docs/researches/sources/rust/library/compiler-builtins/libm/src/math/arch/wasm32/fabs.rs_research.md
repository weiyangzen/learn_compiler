# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/wasm32/fabs.rs

## Purpose

Provides wasm32 absolute-value intrinsics for simple float magnitudes.

## Important APIs/Data Structures

`fabsf(f32) -> f32` and `fabs(f64) -> f64`, both implemented via `.abs()`.

## Control Flow

Each function directly returns the language intrinsic absolute value.

## Dependencies

Depends only on core float methods and parent wasm cfg.

## Integration Points

Re-exported by `arch/wasm32/mod.rs` and selected by public `fabs` wrappers under wasm32 intrinsics.

## Risks

NaN sign/payload behavior should remain compatible with the generic bit-clearing path expected by tests.

## Test/Build Signals

Build signal is wasm32 intrinsics-enabled compilation and public fabs tests.
