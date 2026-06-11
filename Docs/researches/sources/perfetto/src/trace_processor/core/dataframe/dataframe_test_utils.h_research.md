# Research: sources/perfetto/src/trace_processor/core/dataframe/dataframe_test_utils.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe_test_utils.h`
- Purpose: helper types for dataframe/cursor tests.
- Important symbols: `TestRowFetcher` is a minimal `ValueFetcher` backed by a `std::variant` row; `ValueVerifier` implements `CellCallback` and records visited cells; `VerifyData`, `Row`, and `Rows` provide compact expectations.
- Dependencies: cursor, cursor impl, dataframe, specs, gtest/gmock, `NullTermStringView`.
- Integration role: supports end-to-end verification of planned queries and cursor cell decoding without requiring production fetcher implementations.
- Risks: `TestRowFetcher` only supports null/int64/double/string and fatals for iterator-style methods or blob values; `VerifyData` assumes the bitmap-selected column order matches cursor output order and that expected rows fully exhaust cursor results.
- Study notes: tests intentionally instantiate `Cursor<TestRowFetcher>` directly, which exercises `PrepareCursor` plus runtime `Cell` decoding rather than only typed cursor helpers.
