# Research: sources/rust/library/compiler-builtins/libm/src/math/frexp.rs

## Purpose

Defines the public libm wrappers for decompose a float into normalized significand and binary exponent.

## Important APIs/Data Structures

`frexpf16`, `frexpf`, `frexp`, and `frexpf128`; each is cfg-gated by float-width availability where needed.

## Control Flow

The wrappers perform any architecture selection first when present, then delegate to `generic::frexp` and return the value component when the generic routine reports status.

## Dependencies

Depends on `generic::frexp` and, for some functions, `select_implementation!` architecture dispatch.

## Integration Points

Integrates the generic implementation with public symbol-level APIs; public decomposition API consumed by callers needing exponent extraction.

## Risks

The wrapper is thin, so the main risk is dispatch/gating mismatch or losing status behavior by calling the wrong generic helper.

## Test/Build Signals

Relevant signals are successful builds for enabled f16/f32/f64/f128 configurations and the wrapper tests where present.
