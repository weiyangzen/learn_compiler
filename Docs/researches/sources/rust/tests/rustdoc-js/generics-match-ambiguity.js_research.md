# Research: sources/rust/tests/rustdoc-js/generics-match-ambiguity.js

## Purpose
Rustdoc search fixture for `generics-match-ambiguity.js`, paired with local crate sources when present, checking search ranking, filtering, alias behavior, and type-signature matching.

## Important APIs/Data Structures
Top-level fixture constant is `EXPECTED`. Queries under test include `Wrap`, `Wrap<i32>`, `Wrap<i32>, Wrap<i32, u32>`, `Wrap<i32, u32>, Wrap<i32>`, `W3<i32>, W3<i32, u32>`, `W3<i32, u32>, W3<i32>`, `W2<i32>, W2<i32, u32>`, `W2<i32, u32>, W2<i32>`, `W2<i32>, W3<i32, u32>`, `W2<i32>, W2<i32>`. Expected-data fields include `others`, `in_args`. Named expected items include `bar`, `foo`, `baaa`, `baab`, `baac`, `baad`, `baae`, `baaf`, `baag`, `baah`. Expected paths include `generics_match_ambiguity`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 10 distinct query strings captured in the fixture.

## Dependencies
rustdoc-js harness plus generated search index for the fixture crate; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the local rustdoc-js suite; same-basename `.rs` files or auxiliary crates provide indexed items when present. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 88 lines and declares `EXPECTED`. Harness success requires all 10 query expectation sets to match generated parser/search output.
