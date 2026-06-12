# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fmin.rs

## Purpose

Provides IEEE 754-2008 `minNum` style minimum.

## Important APIs/Data Structures

`fmin<F>`

## Control Flow

chooses `x` when `y` is NaN or `x < y`; otherwise chooses `y`, then canonicalizes

## Dependencies

Depends on `Float comparison, NaN checks, and canonicalization`.

## Integration Points

public `fmin*` wrappers in `fmin_fmax.rs`

## Risks

legacy minNum semantics intentionally disregard signed-zero ordering and sNaN distinction

## Test/Build Signals

large wrapper tests in `math/fmin_fmax.rs` validate ordinary, zero, infinity, and NaN cases
