# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fminimum_num.rs

## Purpose

Provides IEEE 754-2019 `minimumNumber` that ignores a single NaN.

## Important APIs/Data Structures

`fminimum_num<F>`

## Control Flow

selects the lesser numeric operand, picks the non-NaN when only one input is NaN, and prefers negative zero/sign when equal

## Dependencies

Depends on `Float comparison, NaN checks, sign tests, and canonicalization`.

## Integration Points

public `fminimum_num*` wrappers

## Risks

single-NaN handling and signed-zero preference are easy to conflate with `minimum` or older `minNum`

## Test/Build Signals

wrapper tests in `math/fminimum_fmaximum_num.rs` cover NaN-number pairs and zero ordering
