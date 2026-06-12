# Research: sources/rust/library/compiler-builtins/libm/src/math/ceil.rs

## Purpose

Defines the public libm wrappers for nearest integer greater than or equal to the input.

## Important APIs/Data Structures

`ceilf16`, `ceilf`, `ceil`, and `ceilf128`; each is cfg-gated by float-width availability where needed.

## Control Flow

The wrappers perform any architecture selection first when present, then delegate to `generic::ceil_status` and return the value component when the generic routine reports status.

## Dependencies

Depends on `generic::ceil_status` and, for some functions, `select_implementation!` architecture dispatch.

## Integration Points

Integrates the generic implementation with public symbol-level APIs; wasm32 intrinsic ceil and required i586 x87 ceil for f64.

## Risks

The wrapper is thin, so the main risk is dispatch/gating mismatch or losing status behavior by calling the wrong generic helper.

## Test/Build Signals

Relevant signals are successful builds for enabled f16/f32/f64/f128 configurations and the wrapper tests where present.
