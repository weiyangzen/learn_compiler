# Research: sources/rust/tests/rustdoc-js/assoc-type-unbound.js

## Purpose
Rustdoc search fixture for `assoc-type-unbound.js`, paired with local crate sources when present, checking search ranking, filtering, alias behavior, and type-signature matching.

## Important APIs/Data Structures
Top-level fixture constant is `EXPECTED`. Queries under test include `MyIter<T> -> Option<T>`, `MyIter<Item=T> -> Option<T>`, `MyIter<T> -> Option<Item=T>`. Expected-data fields include `others`, `correction`. Named expected items include `next`. Expected paths include `assoc_type_unbound::MyIter`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 3 distinct query strings captured in the fixture.

## Dependencies
rustdoc-js harness plus generated search index for the fixture crate; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the local rustdoc-js suite; same-basename `.rs` files or auxiliary crates provide indexed items when present. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 39 lines and declares `EXPECTED`. Harness success requires all 3 query expectation sets to match generated parser/search output.
