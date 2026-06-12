# Research: sources/rust/tests/rustdoc-js/generics-trait.js

## Purpose
Parser fixture for rustdoc search query syntax in `generics-trait.js`, asserting how query strings are tokenized, normalized, rejected, or assigned return constraints.

## Important APIs/Data Structures
Top-level fixture constant is `EXPECTED`. Queries under test include `Result<SomeTrait>`, `Resulx<SomeTrait>`, `Result<SomeTraiz>`, `OtherThingxxxxxxxx`, `OtherThingxxxxxxxy`, `Result<NoSuchTrait>`. Expected-data fields include `in_args`, `returned`, `correction`, `proposeCorrectionFrom`, `proposeCorrectionTo`. Named expected items include `beta`, `bet`, `alpha`, `alef`. Expected paths include `generics_trait`.

## Control Flow
The parser harness loads `PARSED`, runs the rustdoc search parser over each `query`, and compares normalized elements, return constraints, found element counts, and error strings. There are 6 distinct query strings captured in the fixture.

## Dependencies
rustdoc-js harness plus generated search index for the fixture crate; search parser validation path, not crate compilation; `EXPECTED` object contract consumed by the JS search test runner; `PARSED` array contract consumed by parser tests.

## Integration Points
Integrates with the local rustdoc-js suite; same-basename `.rs` files or auxiliary crates provide indexed items when present. Connects directly to query parser behavior before search ranking, making it useful for syntax regressions.

## Risks
Parser fixtures are sensitive to exact normalization of paths, generics, literals, references, tuple/array forms, and diagnostic wording.

## Test/Build Signals
Source is 118 lines and declares `PARSED`. Harness success requires all 6 query expectation sets to match generated parser/search output.
