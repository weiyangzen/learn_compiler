# Research: sources/rust/library/compiler-builtins/libm/src/math/ilogb.rs

## Purpose

Defines the public libm wrappers for extract the unbiased binary exponent as an integer.

## Important APIs/Data Structures

`ilogbf16`, `ilogbf`, `ilogb`, and `ilogbf128`; each is cfg-gated by float-width availability where needed.

## Control Flow

The wrappers perform any architecture selection first when present, then delegate to `generic::ilogb` and return the value component when the generic routine reports status.

## Dependencies

Depends on `generic::ilogb` and, for some functions, `select_implementation!` architecture dispatch.

## Integration Points

Integrates the generic implementation with public symbol-level APIs; public ilogb family with IEEE sentinel behavior for zero, NaN, and infinity.

## Risks

The wrapper is thin, so the main risk is dispatch/gating mismatch or losing status behavior by calling the wrong generic helper.

## Test/Build Signals

Relevant signals are successful builds for enabled f16/f32/f64/f128 configurations and the wrapper tests where present.
