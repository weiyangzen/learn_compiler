# Research: sources/rust/library/core/src/num/imp/dec2flt/parse.rs

## Purpose

`parse.rs` parses byte slices for decimal floating-point input into the compact `Decimal` representation used by dec2flt. It also recognizes non-finite spellings (`inf`, `infinity`, and `nan`) after the caller has handled the optional sign.

## Important APIs and Data Structures

- `parse_number(&[u8]) -> Option<Decimal>` accepts only full-string finite parses.
- `parse_inf_nan<F: Float>(&[u8], negative) -> Option<F>` recognizes case-insensitive special values.
- `parse_partial_number` handles integer, fractional, and exponent components.
- `try_parse_digits`, `try_parse_19digits`, `parse_scientific`, and `parse_8digits` are internal fast digit parsers.
- `MIN_19DIGIT_INT` helps decide when the mantissa has reached 19 digits.

## Control Flow

Finite parsing first consumes integer digits, then optional fractional digits and decimal-point adjustment, then optional scientific exponent. If there are at most 19 digits, it returns the accumulated wrapping mantissa with `many_digits = false`. Longer inputs are reparsed to keep the first 19 significant digits, adjust the exponent, and set `many_digits` when extra significant digits remain.

## Dependencies

The parser uses `dec2flt::common::ByteSlice` and `is_8digits` for fast byte operations, `decimal::Decimal` for output, and the internal `Float` trait for special values.

## Integration Points

`dec2flt::dec2flt` calls `parse_number` before any conversion algorithm. When `parse_number` fails, it calls `parse_inf_nan`; otherwise invalid input becomes `ParseFloatError`. The `many_digits` flag produced here controls whether Eisel-Lemire must be ambiguity-checked.

## Risks

The parser deliberately allows intermediate `u64` wrapping while later logic handles overflow through digit counts. Miscounting digits around leading zeros, decimal points, or exponent syntax can produce the wrong decimal exponent. Special parsing relies on fixed lengths, so changes to accepted spellings must be explicit.

## Test and Build Signals

Signals include syntax rejection tests for partial parses, missing exponent digits, sign-only strings through the caller, case-insensitive non-finite strings, long mantissas, leading/trailing zeros, and exponent saturation. Fast eight-digit parsing should be covered by ordinary finite parses and malformed digit runs.
