# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fmax.rs

## Purpose

Provides IEEE 754-2008 `maxNum` style maximum.

## Important APIs/Data Structures

`fmax<F>`

## Control Flow

chooses `y` when `x` is NaN or less than `y`; otherwise chooses `x`, then canonicalizes the result

## Dependencies

Depends on `Float comparison, NaN checks, and canonicalization`.

## Integration Points

public `fmax*` wrappers in `fmin_fmax.rs`

## Risks

behavior intentionally differs from IEEE 754-2019 around NaNs and signed zero; changing it breaks legacy minNum/maxNum semantics

## Test/Build Signals

large wrapper tests in `math/fmin_fmax.rs` validate NaN, sNaN, zero, infinity, and ordinary ordering cases
