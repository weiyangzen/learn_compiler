# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fmaximum_num.rs

## Purpose

Provides IEEE 754-2019 `maximumNumber` that ignores a single NaN.

## Important APIs/Data Structures

`fmaximum_num<F>`

## Control Flow

selects the greater numeric operand, picks the non-NaN when only one input is NaN, and prefers positive zero/sign when equal

## Dependencies

Depends on `Float comparison, NaN checks, sign tests, and canonicalization`.

## Integration Points

public `fmaximum_num*` wrappers

## Risks

single-NaN versus both-NaN behavior must not be confused with `maximum`; signed-zero preference is observable

## Test/Build Signals

wrapper tests in `math/fminimum_fmaximum_num.rs` cover NaN-number pairs and zero ordering
