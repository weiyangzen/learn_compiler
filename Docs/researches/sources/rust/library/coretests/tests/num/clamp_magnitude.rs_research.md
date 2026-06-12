# Research: sources/rust/library/coretests/tests/num/clamp_magnitude.rs

## Purpose
`clamp_magnitude.rs` verifies `clamp_magnitude` for signed integers and floating-point types.

## Important APIs/Data Structures
- Integer `clamp_magnitude(limit)` is tested on `i8`, `i16`, `i32`, `i64`, `i128`, and `isize`.
- Float `clamp_magnitude(limit)` is tested on `f32` and `f64`.
- Macros `check_int_clamp!` and `check_float_clamp!` share cases across type families.

## Control Flow
Integer tests cover positive and negative clamping, in-range values, exact boundaries, zero limits, `MIN`/`MAX`, `unsigned_abs`, and limits larger than the signed maximum. Float tests cover finite positive/negative values, exact boundaries, zero and negative zero, infinities, infinite limits, and very large finite limits. Dedicated `#[should_panic]` tests assert that negative and NaN float limits are rejected.

## Dependencies
- Depends on primitive numeric inherent methods and constants.
- Uses panic expectations for invalid float limits.

## Integration Points
- Exercises shared numeric API behavior across integer and float implementations.
- Ensures integer semantics handle the asymmetric signed range where `MIN.abs()` cannot fit in the signed type.

## Risks
- Float tests assume exact equality for chosen values; using non-exact decimal values would make this brittle, but current inputs are simple.
- Negative zero is expected to clamp to positive zero in the tested expression.
- Panic messages for negative float limits are checked exactly.

## Test/Build Signals
- Passing indicates signed integer and float magnitude clamping match their documented boundary behavior.
- Failure in panic tests indicates invalid limit validation changed.
