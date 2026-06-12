# Research: sources/rust/tests/rustdoc-js-std/iterator-type-signatures.js

## Purpose
Standard-library rustdoc search fixture for `iterator-type-signatures.js`, checking search over generated std/core documentation for expected items, ordering, aliases, and type matches.

## Important APIs/Data Structures
Top-level fixture constant is `FILTER_CRATE`. Queries under test include `iterator<t> -> option<t>`, `iterator<t>, usize -> option<t>`, `iterator<t>, intoiterator<t> -> ordering`. Expected-data fields include `others`. Named expected items include `max`, `min`, `last`, `next`, `nth`, `cmp`. Expected paths include `std::iter::Iterator`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 3 distinct query strings captured in the fixture.

## Dependencies
generated search index for the standard library documentation; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the standard-library rustdoc-js suite, so it validates search behavior over real std/core APIs rather than a local mini-crate. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 29 lines and declares `EXPECTED`. Harness success requires all 3 query expectation sets to match generated parser/search output.
