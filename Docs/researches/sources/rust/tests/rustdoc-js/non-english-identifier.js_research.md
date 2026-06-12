# Research: sources/rust/tests/rustdoc-js/non-english-identifier.js

## Purpose
This JavaScript test specification drives the rustdoc search harness for `non-english-identifier`. It describes search queries and expected result buckets so changes in rustdoc search ranking, parsing, or filtering are caught by the generated docs test.
Primary query surface: `中文`, `_0Mixed中英文`, `my_crate::中文API`, `类型A,类型B<约束C>->返回类型<关联类型=路径::约束D>`, `my_crate 中文宏!`, `非法符号——`.

## Important APIs/Data Structures
- Search harness data: `EXPECTED` constant, `PARSED` constant, `others` expectation field, `in_args` expectation field, `returned` expectation field, `foundElems` expectation field, `userQuery` expectation field.
- Queries under test: `中文`, `_0Mixed中英文`, `my_crate::中文API`, `类型A,类型B<约束C>->返回类型<关联类型=路径::约束D>`, `my_crate 中文宏!`, `非法符号——`, `加法`, `加法宏`, `加法A`, `可迭代->可选`.
- Declared Rust surface: static/const `PARSED`, static/const `EXPECTED`.

## Control Flow
- The rustdoc-js harness loads this file after generating documentation for the matching Rust crate, evaluates the exported constants, runs each query through the browser/search implementation, and compares categorized results against the expected arrays.
- Parsed-query expectations run before result matching and validate how the search parser tokenizes type/path syntax.

## Dependencies
- Depends on rustdoc-js test harness conventions: global constants such as `EXPECTED`, `FILTER_CRATE`, `PARSED`, and result buckets named `others`, `in_args`, or `returned`.

## Integration Points
- Pairs with `sources/rust/tests/rustdoc-js/non-english-identifier.rs` as the source crate whose generated search index is queried.
- Integrates with rustdoc search ranking, parser, type-signature indexing, and re-export/method deduplication logic.

## Risks
- Search expectations are order-sensitive when result arrays encode ranking; small ranking or path-format changes can cause failures even when results still look reasonable to users.
- Query syntax coverage can become stale if rustdoc search parser behavior changes without updating the expected parsed form and buckets together.

## Test/Build Signals
- File size signal: 178 lines, read directly from the listed source file.
- A passing signal is that every `EXPECTED`/parsed-query entry matches rustdoc-js harness output for the paired crate.
