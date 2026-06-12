# Research: sources/rust/tests/rustdoc-js-std/parser-errors.js

## Purpose
Parser fixture for rustdoc search query syntax in `parser-errors.js`, asserting how query strings are tokenized, normalized, rejected, or assigned return constraints.

## Important APIs/Data Structures
Top-level fixture constant is `PARSED`. Queries under test include `<P>`, `-> <P>`, `a<"P">`, `"P" "P"`, `"P","P"`, `P,\`, `"p" p`, `"p",p`, `"const": p`, `a<:a>`, and additional queries. Expected-data fields include `returned`, `elems`. Named expected items include `p`, `x`, `y`. Parser error expectations include `Found generics without a path`, `Unexpected `\`, `Cannot have more than one element if you use quotes`, `Cannot have more than one literal search element`, `Cannot use literal search when there is more than one element`, `Cannot use quotes on type filter`, `Expected type filter before `:``, `Unexpected `::`: paths cannot start with `::``, and more parser outcomes.

## Control Flow
The parser harness loads `PARSED`, runs the rustdoc search parser over each `query`, and compares normalized elements, return constraints, found element counts, and error strings. There are 51 distinct query strings captured in the fixture.

## Dependencies
generated search index for the standard library documentation; search parser validation path, not crate compilation; `PARSED` array contract consumed by parser tests.

## Integration Points
Integrates with the standard-library rustdoc-js suite, so it validates search behavior over real std/core APIs rather than a local mini-crate. Connects directly to query parser behavior before search ranking, making it useful for syntax regressions.

## Risks
Parser fixtures are sensitive to exact normalization of paths, generics, literals, references, tuple/array forms, and diagnostic wording.

## Test/Build Signals
Source is 487 lines and declares `PARSED`. Harness success requires all 51 query expectation sets to match generated parser/search output.
