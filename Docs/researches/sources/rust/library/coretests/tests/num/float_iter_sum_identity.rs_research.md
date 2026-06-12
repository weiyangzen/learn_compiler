# Research: sources/rust/library/coretests/tests/num/float_iter_sum_identity.rs

## Purpose
`float_iter_sum_identity.rs` verifies that iterator summation over a single negative zero preserves the sign of zero for floats.

## Important APIs/Data Structures
- `Iterator::sum` for `f32` and `f64`.
- Array `.iter()` and `.into_iter()` paths.
- Reciprocal comparison `1. / x` distinguishes `-0.0` from `+0.0`.

## Control Flow
Four tests create `x` as `-0.0`, sum a one-element array by reference or by value, and compare `1. / x` with `1. / still_x`. For negative zero, both reciprocals must be negative infinity; if summation changed the sign to positive zero, the assertion would fail.

## Dependencies
- Depends only on primitive float arithmetic and iterator summation implementations.
- Uses IEEE signed-zero behavior.

## Integration Points
- Covers the accumulation identity used by `Sum` implementations for `f32` and `f64`.
- Complements broader float parsing/formatting tests by checking arithmetic trait behavior.

## Risks
- The test relies on reciprocal sign semantics to observe signed zero.
- Only singleton iterators are covered; multi-element cancellation behavior is outside this file.

## Test/Build Signals
- Passing indicates `Sum` for `f32` and `f64` does not replace a lone `-0.0` with `+0.0`.
- Failures indicate a regression in float iterator accumulation identity handling.
