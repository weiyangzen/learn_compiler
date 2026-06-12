# Research: sources/rust/tests/rustdoc-js/hof.js

## Purpose
Rustdoc search fixture for `hof.js`, paired with local crate sources when present, checking search ranking, filtering, alias behavior, and type-signature matching.

## Important APIs/Data Structures
Top-level fixture constant is `EXPECTED`. Queries under test include `u32 -> !`, `bool, (first<u32> -> !) -> ()`, `u8, (second<u32> -> !) -> ()`, `i8, (third<u32> -> !) -> ()`, `char, (u32 -> !) -> ()`, `(first<u32> -> !) -> ()`, `(second<u32> -> !) -> ()`, `(third<u32> -> !) -> ()`, `(u32 -> !) -> ()`, `(str, str -> i8) -> ()`, and additional queries. Expected-data fields include `others`. Named expected items include `fn_ptr`, `fn_once`, `fn_mut`, `fn_`, `multiple`. Expected paths include `hof`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 28 distinct query strings captured in the fixture.

## Dependencies
rustdoc-js harness plus generated search index for the fixture crate; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the local rustdoc-js suite; same-basename `.rs` files or auxiliary crates provide indexed items when present. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 173 lines and declares `EXPECTED`. Harness success requires all 28 query expectation sets to match generated parser/search output.
