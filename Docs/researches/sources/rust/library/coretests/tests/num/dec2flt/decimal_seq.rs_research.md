# Research: sources/rust/library/coretests/tests/num/dec2flt/decimal_seq.rs

## Purpose
`decimal_seq.rs` tests the digit-sequence parser and trimming helper used by decimal-to-float conversion internals.

## Important APIs/Data Structures
- `DecimalSeq`, `DecimalSeq::default`, and `DecimalSeq::MAX_DIGITS`.
- `DecimalSeq::trim()`.
- `parse_decimal_seq(bytes)`.
- Fields `digits`, `num_digits`, `decimal_point`, and `truncated`.

## Control Flow
`test_trim` seeds the first four digits, sets `num_digits` larger than the meaningful content, calls `trim`, and expects trailing zero digit slots to be ignored so `num_digits` becomes four. `test_parse` parses `"1.234"`, constructs an expected `DecimalSeq` with digits `[1, 2, 3, 4]`, decimal point `1`, and `truncated: false`, then compares the full structure.

## Dependencies
- Depends on private `core::num::imp::dec2flt::decimal_seq` internals.
- Uses byte-string input because the parser consumes bytes.

## Integration Points
- Included by `dec2flt/mod.rs`.
- Validates an early parsing representation that feeds later decimal-to-binary conversion algorithms.

## Risks
- The fixture set is intentionally small and may not cover truncation, long inputs, signs, or exponent syntax.
- The test compares the entire fixed-size digit buffer, so representation changes would require updates.

## Test/Build Signals
- Passing indicates basic digit extraction and trimming behavior are stable.
- Build failures indicate changes to the internal `DecimalSeq` shape or parser API.
