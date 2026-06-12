# Research: sources/rust/tests/ui/editions/edition-keywords-2018-2015-expansion.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-keywords-2018-2015-expansion.rs` (edition keywords 2018 2015 expansion).

## Important APIs/Data Structures
- Functions/methods: `main`.
- Attributes/directives in code: `macro_use`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- declares extern crates `edition_kw_macro_2015`.
- compiletest auxiliary directives: `aux-build:edition-kw-macro-2015.rs`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2018`, `aux-build:edition-kw-macro-2015.rs`, `check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 17 line(s), so review should focus on the local regression rather than broad project behavior.
