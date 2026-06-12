# Research: sources/rust/library/core/src/num/imp/int_log10.rs

## Purpose

`int_log10.rs` implements internal integer base-10 logarithms for primitive integer types after callers have handled invalid nonpositive inputs. It is optimized for const evaluation and branch-light runtime execution.

## Important APIs and Data Structures

- Unsigned helpers `u8`, `u16`, `u32`, `u64`, `u128`, and `usize` accept `NonZero` values.
- Signed helpers `i8`, `i16`, `i32`, `i64`, and `i128` return `Option<u32>` for positive values only.
- `panic_for_nonpositive_argument()` centralizes the public panic path.
- Internal functions `u8_impl`, `less_than_5`, `u32_impl`, `u64_impl`, and `u128_impl` compute the actual logarithms.

## Control Flow

Small values use arithmetic constants that encode threshold comparisons in high bits. Wider values divide by large powers of ten to reduce into the small helper, accumulating digit-group offsets. Signed wrappers reject nonpositive values and unsigned wrappers use `NonZero` to encode the precondition.

## Dependencies

The file depends on `crate::num::NonZero` and `crate::hint::assert_unchecked` for optimizer assumptions. It uses target pointer-width configuration for `usize`.

## Integration Points

These helpers support primitive integer `ilog10` implementations and numeric formatting length calculations. `fmt.rs` indirectly relies on `checked_ilog10` behavior for small numeric parts.

## Risks

The threshold constants are dense and easy to break. `assert_unchecked` assumes monotonicity and valid maximum bounds; incorrect computations could introduce undefined behavior through false optimizer assumptions. Signed handling must not accept zero or negative values.

## Test and Build Signals

Signals include exhaustive tests for `u8`/`u16`, boundary powers of ten for all widths, signed negative and zero cases, pointer-width-specific `usize` builds, const-evaluation tests, and panic-message checks through public APIs.
