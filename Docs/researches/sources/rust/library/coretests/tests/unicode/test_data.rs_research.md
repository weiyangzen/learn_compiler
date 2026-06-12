# Research: sources/rust/library/coretests/tests/unicode/test_data.rs

## Purpose

`test_data.rs` is generated Unicode fixture data for `coretests` Unicode tests. It captures property ranges and case-mapping tables used to validate `core` Unicode behavior against generated reference data.

## Important APIs and Data Structures

- `RangeInclusive<char>` backs property tables for contiguous Unicode scalar ranges.
- Property tables include `ALPHABETIC`, `CASE_IGNORABLE`, `GRAPHEME_EXTEND`, `LOWERCASE`, `LT`, `N`, `UPPERCASE`, and `WHITE_SPACE`.
- Case conversion tables include `TO_LOWER`, `TO_UPPER`, and `TO_TITLE` with entries shaped as `(char, [char; 3])`.
- `'\u{0}'` is used as padding in fixed-size three-character case-mapping outputs.

## Control Flow

The file has no executable control flow. Tests import the static tables, then iterate or search the ranges/mappings to compare library Unicode predicates and conversions with this generated reference.

## Dependencies

The only direct code dependency is `std::ops::RangeInclusive`. Its semantic dependency is the Rust Unicode table generator noted in the file header: `./x run src/tools/unicode-table-generator`.

## Integration Points

The tables are `pub(super)`, so they are intended for the sibling Unicode test module rather than public library consumers. They integrate generated Unicode data into `library/coretests/tests/unicode.rs` style tests without changing the production `core::unicode` tables directly.

## Risks

Manual edits are risky because the file is generated and long. Count mismatches in array lengths, stale Unicode data, incorrect range boundaries, or missing padding in case mappings can produce false test failures or hide regressions in Unicode behavior.

## Test and Build Signals

Build signals are ordinary `coretests` compilation and type-checking of all fixed-size arrays. Test signals come from Unicode tests that consume these fixtures and should fail if a `char` predicate or case-mapping implementation diverges from the generated tables.
