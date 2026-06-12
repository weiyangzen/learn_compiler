# Research: sources/rust/library/compiler-builtins/libm/src/math/copysign.rs

## Purpose

Defines the public libm wrappers for copy the sign of the second operand onto the magnitude of the first.

## Important APIs/Data Structures

`copysignf16`, `copysignf`, `copysign`, and `copysignf128`; each is cfg-gated by float-width availability where needed.

## Control Flow

The wrappers perform any architecture selection first when present, then delegate to `generic::copysign` and return the value component when the generic routine reports status.

## Dependencies

Depends on `generic::copysign` and, for some functions, `select_implementation!` architecture dispatch.

## Integration Points

Integrates the generic implementation with public symbol-level APIs; public libm sign-bit API for all enabled float widths.

## Risks

The wrapper is thin, so the main risk is dispatch/gating mismatch or losing status behavior by calling the wrong generic helper.

## Test/Build Signals

Relevant signals are successful builds for enabled f16/f32/f64/f128 configurations and the wrapper tests where present.
