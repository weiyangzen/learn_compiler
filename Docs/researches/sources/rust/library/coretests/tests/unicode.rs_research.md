# Research: sources/rust/library/coretests/tests/unicode.rs

## Purpose

This file validates Unicode property and case-mapping lookup tables exposed through `core::unicode::unicode_data` and selected `char` methods. It compares generated lookup functions against local test data ranges and mappings, while also checking that the bundled Unicode major version is at least 10.

## Important APIs and Data Structures

- `core::char::UNICODE_VERSION`: used to assert a minimum Unicode major version.
- `core::unicode::unicode_data`: tested modules include `alphabetic`, `case_ignorable`, `lt`, `grapheme_extend`, `lowercase`, `n`, `uppercase`, `white_space`, and `conversions`.
- `std::ops::RangeInclusive<char>`: represents expected true ranges for boolean Unicode properties.
- Local `test_data` module: provides `ALPHABETIC`, `CASE_IGNORABLE`, `LT`, `GRAPHEME_EXTEND`, `LOWERCASE`, `N`, `UPPERCASE`, `WHITE_SPACE`, `TO_LOWER`, `TO_UPPER`, and `TO_TITLE`.
- `char` methods: `is_alphabetic`, `is_titlecase`, `is_lowercase`, `is_numeric`, `is_uppercase`, and `is_whitespace`.

## Control Flow

- `version` destructures `UNICODE_VERSION` and requires the major version to be at least 10.
- `test_boolean_property` walks from `'\u{80}'` through every supplied inclusive range. It asserts false before each range, true inside each range, advances to the character after the range, and finally asserts false through `char::MAX`.
- `test_case_mapping` walks sparse mapping entries. It asserts fallback behavior for unmapped characters before each key, exact lookup output at each key, and fallback behavior after the last key through `char::MAX`.
- Property-specific tests call `test_boolean_property` for core unicode-data lookup functions; several also cross-check equivalent public `char` predicates.
- Case conversion tests call `test_case_mapping` for lowercase, uppercase, and titlecase. Lowercase and uppercase fallback to `[c, '\0', '\0']`; titlecase fallback delegates to uppercase conversion.

## Dependencies

- Imports `core::unicode::unicode_data` and `std::ops::RangeInclusive`.
- Depends on the sibling `test_data` module declared by `mod test_data;`; this file assumes the listed range and mapping constants are sorted and non-overlapping.
- Uses `#[track_caller]` on helper functions so assertion failures point at the property-specific caller.
- Most exhaustive Unicode scans are annotated `#[cfg_attr(miri, ignore)]` because they are too slow under Miri.

## Integration Points

- Bridges generated Unicode data tables to public `char` classification methods for alphabetic, titlecase, lowercase, numeric, uppercase, and whitespace behavior.
- Exercises private or internal unicode-data lookup modules directly, giving a tighter signal than only testing public `char` APIs.
- The exhaustive range walking validates both positive table entries and negative gaps, which is important for compressed Unicode tables.
- Case mapping tests validate the three-character array representation used by conversion lookups and fallback behavior for unmapped code points.

## Risks

- The helpers iterate large portions of the Unicode scalar range, so they are intentionally skipped under Miri and can be expensive compared with narrow unit tests.
- Correctness depends on `test_data` being sorted by increasing range/key; if not, the helper's `start` advancement would produce misleading failures or miss intended coverage.
- The scan begins at `'\u{80}'`, so ASCII behavior is not covered by these helpers.
- Advancing with `char::from_u32(end + 1).unwrap()` assumes no supplied range ends at `char::MAX`; such a range would panic before the final loop.
- This file checks a minimum Unicode major version rather than an exact version, so data upgrades are allowed but may require synchronized fixture updates.

## Test and Build Signals

- Passing tests signal that unicode-data lookup functions match the local generated fixtures across non-ASCII scalar values.
- Passing cross-checks with `char` methods signal that public character classification remains wired to the expected Unicode properties.
- `#[cfg_attr(miri, ignore)]` means regular test runs provide the full signal, while Miri runs deliberately omit the slow exhaustive scans.
- Failures include the offending character in assertion messages, making table boundary and mapping regressions easier to locate.
