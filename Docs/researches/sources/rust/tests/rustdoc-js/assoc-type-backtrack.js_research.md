# Research: sources/rust/tests/rustdoc-js/assoc-type-backtrack.js

## Purpose
Rustdoc search fixture for `assoc-type-backtrack.js`, paired with local crate sources when present, checking search ranking, filtering, alias behavior, and type-signature matching.

## Important APIs/Data Structures
Top-level fixture constant is `EXPECTED`. Queries under test include `mytrait, mytrait2 -> T`, `mytrait<U>, mytrait2 -> T`, `cloned<mytrait>, mytrait2 -> T`, `cloned<mytrait<U>>, mytrait2 -> T`, `mytrait<Item=U>, mytrait2 -> T`, `mytrait<T>, mytrait2 -> T`, `mytrait<Item=T>, mytrait2 -> T`, `mytrait<T> -> Option<T>`, `mytrait<Item=T> -> Option<T>`, `cloned<mytrait<U>> -> Option<T>`, and additional queries. Expected-data fields include `others`, `correction`. Named expected items include `fold`, `next`, `into_future`, `into_future_2`. Expected paths include `assoc_type_backtrack::MyTrait`, `assoc_type_backtrack::Cloned`, `assoc_type_backtrack::MyIntoFuture`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 25 distinct query strings captured in the fixture.

## Dependencies
rustdoc-js harness plus generated search index for the fixture crate; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the local rustdoc-js suite; same-basename `.rs` files or auxiliary crates provide indexed items when present. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 181 lines and declares `EXPECTED`. Harness success requires all 25 query expectation sets to match generated parser/search output.
