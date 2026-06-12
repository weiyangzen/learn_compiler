# Research: sources/rust/tests/ui/editions/edition-keywords-2018-2018-parsing.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-keywords-2018-2018-parsing.rs` (edition keywords 2018 2018 parsing). It carries expected diagnostics such as `ERROR macro expansion ends with an incomplete expression`, `ERROR expected identifier, found keyword `async``, `ERROR no rules expected `r#async``, plus 1 more.

## Important APIs/Data Structures
- Functions/methods: `main`, `r`, `check_async`.
- Macros: `local_passes_ident`, `local_passes_tt`.
- Attributes/directives in code: `macro_use`.
- Expected diagnostics: `ERROR macro expansion ends with an incomplete expression`, `ERROR expected identifier, found keyword `async``, `ERROR no rules expected `r#async``, `ERROR no rules expected keyword `async``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 4 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `edition_kw_macro_2018`.
- compiletest auxiliary directives: `aux-build:edition-kw-macro-2018.rs`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2018`, `aux-build:edition-kw-macro-2018.rs`.
- Expected diagnostics are part of the pass condition: 4 marker(s) are present.
- The source has 41 line(s), so review should focus on the local regression rather than broad project behavior.
