# Research: sources/rust/src/tools/unicode-table-generator/src/main.rs

Purpose

This is the Unicode table generator entry point. It downloads or reuses Unicode Character Database files, parses selected properties and case mappings, chooses compact encodings, emits `unicode_data.rs`, and emits matching Unicode test data.

Important APIs/Data Structures

- `PROPERTIES` lists generated property sets: `Alphabetic`, `Lowercase`, `Uppercase`, `Case_Ignorable`, `Grapheme_Extend`, `White_Space`, `N`, and `Lt`.
- `UnicodeData` stores property ranges and non-ASCII lower/title/upper mappings.
- `load_data()` fetches UCD files, parses `CoreProperty`, `Property`, `UnicodeData`, and `SpecialCaseMapping`, filters ASCII, and builds ranges.
- `to_mapping`, `ranges_from_set`, `fmt_list`, `version`, and `generate_tests` are utility functions for normalization and output.

Control Flow

`main` requires two output paths, calls `load_data`, iterates properties, emits whitespace through the cascading encoder and other sets through the bitset/skiplist selector, appends case mapping output, includes `range_search.rs`, writes the Unicode version constant, wraps each generated module, writes generated tests, and prints a reminder to run formatting. `load_data` handles property parsing, category normalization for numeric classes, simple and special case mappings, conditional special-case exclusion, ASCII filtering, and sorted range construction.

Dependencies

The generator depends on `ucd_parse`, local modules `cascading_map`, `case_mapping`, `fmt_helpers`, `raw_emitter`, `skiplist`, and `unicode_download`, plus standard collections and formatting APIs. It also depends on Unicode data files under `unicode-downloads`, created by the downloader.

Integration Points

The generated table file is intended for `library/core/src/unicode/unicode_data.rs`; the test file is intended for `library/coretests/tests/unicode/test_data.rs`. Generated modules expose property `lookup` functions and conversion functions consumed by core Unicode code.

Risks

The generator fetches the latest Unicode data unless the download directory already exists, so outputs can change with upstream Unicode releases. It filters ASCII from generated property and case tables because ASCII is handled separately. Parsing and version extraction rely on current UCD file naming and README text. Any new property shape, out-of-plane case mapping, or changed whitespace bounds can assert.

Test/Build Signals

The tool expects exactly two output arguments. A successful run writes both files and reports total byte counts. Follow-up signals are `x fmt`, core build success, and core Unicode tests generated from the same parsed data.
