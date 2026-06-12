# Research: sources/rust/library/compiler-builtins/libm/src/math/floor.rs

## Purpose

Defines the public libm wrappers for nearest integer less than or equal to the input.

## Important APIs/Data Structures

`floorf16`, `floorf`, `floor`, and `floorf128`; each is cfg-gated by float-width availability where needed.

## Control Flow

The wrappers perform any architecture selection first when present, then delegate to `generic::floor_status` and return the value component when the generic routine reports status.

## Dependencies

Depends on `generic::floor_status` and, for some functions, `select_implementation!` architecture dispatch.

## Integration Points

Integrates the generic implementation with public symbol-level APIs; wasm32 intrinsic floor and required i586 x87 floor for f64.

## Risks

The wrapper is thin, so the main risk is dispatch/gating mismatch or losing status behavior by calling the wrong generic helper.

## Test/Build Signals

Relevant signals are successful builds for enabled f16/f32/f64/f128 configurations and the wrapper tests where present.
