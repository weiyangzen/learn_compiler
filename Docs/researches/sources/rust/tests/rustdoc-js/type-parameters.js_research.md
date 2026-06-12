# Research: sources/rust/tests/rustdoc-js/type-parameters.js

## Purpose
This JavaScript test specification drives the rustdoc search harness for `type-parameters`. It describes search queries and expected result buckets so changes in rustdoc search ranking, parsing, or filtering are caught by the generated docs test.
Primary query surface: `-> trait:Some`, `-> generic:T`, `A -> B`, `A -> A`, `A, A`, `A, B`.

## Important APIs/Data Structures
- Search harness data: `EXPECTED` constant, `others` expectation field, `in_args` expectation field.
- Queries under test: `-> trait:Some`, `-> generic:T`, `A -> B`, `A -> A`, `A, A`, `A, B`, `Other, Other`, `generic:T`, `generic:Other`, `trait:Other`.
- Declared Rust surface: static/const `EXPECTED`.

## Control Flow
- The rustdoc-js harness loads this file after generating documentation for the matching Rust crate, evaluates the exported constants, runs each query through the browser/search implementation, and compares categorized results against the expected arrays.

## Dependencies
- Depends on rustdoc-js test harness conventions: global constants such as `EXPECTED`, `FILTER_CRATE`, `PARSED`, and result buckets named `others`, `in_args`, or `returned`.

## Integration Points
- Pairs with `sources/rust/tests/rustdoc-js/type-parameters.rs` as the source crate whose generated search index is queried.
- Integrates with rustdoc search ranking, parser, type-signature indexing, and re-export/method deduplication logic.

## Risks
- Search expectations are order-sensitive when result arrays encode ranking; small ranking or path-format changes can cause failures even when results still look reasonable to users.
- Query syntax coverage can become stale if rustdoc search parser behavior changes without updating the expected parsed form and buckets together.

## Test/Build Signals
- File size signal: 86 lines, read directly from the listed source file.
- A passing signal is that every `EXPECTED`/parsed-query entry matches rustdoc-js harness output for the paired crate.
