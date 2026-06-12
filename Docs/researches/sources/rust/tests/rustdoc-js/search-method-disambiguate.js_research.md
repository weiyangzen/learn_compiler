# Research: sources/rust/tests/rustdoc-js/search-method-disambiguate.js

## Purpose
This JavaScript test specification drives the rustdoc search harness for `search-method-disambiguate`. It describes search queries and expected result buckets so changes in rustdoc search ranking, parsing, or filtering are caught by the generated docs test.

## Important APIs/Data Structures
- Search harness data: `EXPECTED` constant, `FILTER_CRATE` constant.
- Declared Rust surface: static/const `FILTER_CRATE`, static/const `EXPECTED`.

## Control Flow
- The rustdoc-js harness loads this file after generating documentation for the matching Rust crate, evaluates the exported constants, runs each query through the browser/search implementation, and compares categorized results against the expected arrays.
- `FILTER_CRATE` narrows result matching to a crate context, so expected paths are interpreted relative to that filter.

## Dependencies
- Depends on rustdoc-js test harness conventions: global constants such as `EXPECTED`, `FILTER_CRATE`, `PARSED`, and result buckets named `others`, `in_args`, or `returned`.

## Integration Points
- Pairs with `sources/rust/tests/rustdoc-js/search-method-disambiguate.rs` as the source crate whose generated search index is queried.
- Integrates with rustdoc search ranking, parser, type-signature indexing, and re-export/method deduplication logic.

## Risks
- Search expectations are order-sensitive when result arrays encode ranking; small ranking or path-format changes can cause failures even when results still look reasonable to users.

## Test/Build Signals
- File size signal: 28 lines, read directly from the listed source file.
- A passing signal is that every `EXPECTED`/parsed-query entry matches rustdoc-js harness output for the paired crate.
