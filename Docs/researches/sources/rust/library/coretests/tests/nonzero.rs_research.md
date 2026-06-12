# Research: sources/rust/library/coretests/tests/nonzero.rs

## Purpose
`nonzero.rs` tests `core::num::NonZero<T>` construction, niche layout, parsing, conversions, bit operations, formatting, const methods, arithmetic integration, and bit-position helpers.

## Important APIs/Data Structures
- `NonZero<T>` and `IntErrorKind`.
- Constructors and conversions: `new`, `new_unchecked`, `TryFrom`, `From`, `from_ascii`, `from_ascii_radix`, `from_str_radix`, and `FromStr`.
- Methods: `get`, `leading_zeros`, `trailing_zeros`, `isolate_highest_one`, `isolate_lowest_one`, `highest_one`, `lowest_one`, and `bit_width`.
- Local `atom` module validates const-pattern matching with a private `NonZero` field.

## Control Flow
The tests begin with construction and `Option<NonZero<T>>` size equality, then verify matching on `Option` values with `NonZero`, vectors, `Rc`, `Arc`, and strings. Parsing tests compare success and exact error kinds for zero, invalid digits, and overflow. Bitwise OR and OR-assign tests cover `NonZero | NonZero`, integer operands, and zero operands. Later tests iterate across signed and unsigned integer families to validate zero counts, isolated bits, highest/lowest bit indexes, unsigned division/remainder, negation, formatting parity with integers, and unsigned bit width.

## Dependencies
- Depends on `core::num`, `core::option::Option::None`, and selected `std` types for `Vec`, `String`, `Rc`, and `Arc`.
- Uses `size_of` from the prelude/imported environment.

## Integration Points
- Exercises the niche optimization that makes `Option<NonZero<T>>` layout-compatible in size with `NonZero<T>`.
- Validates parsing and formatting behavior against integer APIs.
- Const tests guard compile-time usability of `NonZero` constructors and accessors.

## Risks
- `new_unchecked` assumes nonzero inputs; misuse would be undefined behavior outside controlled tests.
- Exact `IntErrorKind` assertions couple the tests to parsing error classification.
- The signed bit helper tests rely on shift behavior for negative values and per-type bit widths.

## Test/Build Signals
- Passing indicates `NonZero` maintains its layout niche, integer-like parsing/formatting, const behavior, and bit helper semantics.
- Failures often indicate niche layout regressions, parser error drift, or incorrect signed/unsigned bit logic.
