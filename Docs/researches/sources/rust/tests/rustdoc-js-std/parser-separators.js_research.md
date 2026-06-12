# Research: sources/rust/tests/rustdoc-js-std/parser-separators.js

## Purpose
Parser fixture for rustdoc search query syntax in `parser-separators.js`, asserting how query strings are tokenized, normalized, rejected, or assigned return constraints.

## Important APIs/Data Structures
Top-level fixture constant is `PARSED`. Queries under test include `aaaaaa	b`, `aaaaaa,	b`, `a b`, `a,b`, `a\tb`, `a<b c>`, `a<b,c>`, `a<b\tc>`. Expected-data fields include `returned`, `elems`. Named expected items include `aaaaaa b`, `aaaaaa`, `b`, `a b`, `a`, `b c`, `c`. Parser error expectations include `null`.

## Control Flow
The parser harness loads `PARSED`, runs the rustdoc search parser over each `query`, and compares normalized elements, return constraints, found element counts, and error strings. There are 8 distinct query strings captured in the fixture.

## Dependencies
generated search index for the standard library documentation; search parser validation path, not crate compilation; `PARSED` array contract consumed by parser tests.

## Integration Points
Integrates with the standard-library rustdoc-js suite, so it validates search behavior over real std/core APIs rather than a local mini-crate. Connects directly to query parser behavior before search ranking, making it useful for syntax regressions.

## Risks
Parser fixtures are sensitive to exact normalization of paths, generics, literals, references, tuple/array forms, and diagnostic wording.

## Test/Build Signals
Source is 187 lines and declares `PARSED`. Harness success requires all 8 query expectation sets to match generated parser/search output.
