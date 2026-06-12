# Research: sources/rust/tests/rustdoc-js-std/parser-generics.js

## Purpose
Parser fixture for rustdoc search query syntax in `parser-generics.js`, asserting how query strings are tokenized, normalized, rejected, or assigned return constraints.

## Important APIs/Data Structures
Top-level fixture constant is `PARSED`. Queries under test include `A<B<C<D>,  E>`, `p<>,u8`, `"p"<a>`, `p<u<x>>`, `p<u<x>, r>`, `p<u<x, r>>`. Expected-data fields include `returned`, `elems`. Named expected items include `p`, `u8`, `a`, `u`, `x`, `r`. Parser error expectations include `Unclosed `<``, `null`.

## Control Flow
The parser harness loads `PARSED`, runs the rustdoc search parser over each `query`, and compares normalized elements, return constraints, found element counts, and error strings. There are 6 distinct query strings captured in the fixture.

## Dependencies
generated search index for the standard library documentation; search parser validation path, not crate compilation; `PARSED` array contract consumed by parser tests.

## Integration Points
Integrates with the standard-library rustdoc-js suite, so it validates search behavior over real std/core APIs rather than a local mini-crate. Connects directly to query parser behavior before search ranking, making it useful for syntax regressions.

## Risks
Parser fixtures are sensitive to exact normalization of paths, generics, literals, references, tuple/array forms, and diagnostic wording.

## Test/Build Signals
Source is 173 lines and declares `PARSED`. Harness success requires all 6 query expectation sets to match generated parser/search output.
