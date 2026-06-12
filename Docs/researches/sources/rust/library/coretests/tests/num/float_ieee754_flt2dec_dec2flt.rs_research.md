# Research: sources/rust/library/coretests/tests/num/float_ieee754_flt2dec_dec2flt.rs

## Purpose
`float_ieee754_flt2dec_dec2flt.rs` documents and tests IEEE 754 external-character-sequence behavior for float formatting and parsing.

## Important APIs/Data Structures
- `string_roundtrip<T>(x)` formats a float with `Display`, parses it back with `FromStr`, and returns the result.
- `float_test!` expands shared tests across supported float types.
- `assert_biteq` checks bit equality, including signed zero and infinity.
- `Float` constants provide `INFINITY`, `NEG_INFINITY`, and `NAN`.

## Control Flow
The helper performs a `to_string().parse()` round trip. Macro-generated tests assert that signed zero and signed infinity keep distinct bit patterns through string conversion. Additional tests accept standard textual forms for infinity and NaN, including case-insensitive parse inputs and optional plus signs where permitted. `f16` is gated, and `f128`/const variants are disabled in the macro attributes.

## Dependencies
- Depends on `core::fmt`, `core::str::FromStr`, and shared numeric test macros from `crate::num`.
- Uses IEEE 754 requirements as the behavioral oracle rather than only Rust implementation details.

## Integration Points
- Connects float-to-decimal formatting (`flt2dec`) and decimal-to-float parsing (`dec2flt`) through round-trip tests.
- Complements exact parser tests by focusing on standards-facing string behavior.

## Risks
- NaN payload/sign preservation is not asserted; only `is_nan()` and accepted strings are tested.
- The file comments emphasize standard compliance, so changes should distinguish Rust implementation choices from IEEE requirements.
- `f128` coverage is explicitly disabled until parsing/printing support exists.

## Test/Build Signals
- Passing indicates supported float types preserve signed zeros/infinities and accept/emit required special-value strings.
- Disabled attributes signal known gaps for const and `f128` coverage.
