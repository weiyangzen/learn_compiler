# Research: sources/rust/tests/rustdoc-js-std/simd-type-signatures.js

## Purpose
Standard-library rustdoc search fixture for `simd-type-signatures.js`, checking search over generated std/core documentation for expected items, ordering, aliases, and type matches.

## Important APIs/Data Structures
Top-level fixture constant is `FILTER_CRATE`. Queries under test include `simd<i16>, simd<i16> -> simd<i16>`, `simd<i8>, simd<i8> -> simd<i8>`. Expected-data fields include `others`. Named expected items include `simd_max`, `simd_min`, `saturating_add`, `saturating_sub`, `simd_clamp`. Expected paths include `std::simd::Simd`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 2 distinct query strings captured in the fixture.

## Dependencies
generated search index for the standard library documentation; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the standard-library rustdoc-js suite, so it validates search behavior over real std/core APIs rather than a local mini-crate. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 70 lines and declares `EXPECTED`. Harness success requires all 2 query expectation sets to match generated parser/search output.
