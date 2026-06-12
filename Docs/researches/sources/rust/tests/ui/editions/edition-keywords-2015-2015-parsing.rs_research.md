# Research: sources/rust/tests/ui/editions/edition-keywords-2015-2015-parsing.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-keywords-2015-2015-parsing.rs` (edition keywords 2015 2015 parsing). It carries expected diagnostics such as `ERROR no rules expected `r#async``, `ERROR no rules expected `async``.

## Important APIs/Data Structures
- Functions/methods: `async`, `check_async`, `main`.
- Attributes/directives in code: `macro_use`.
- Expected diagnostics: `ERROR no rules expected `r#async``, `ERROR no rules expected `async``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `edition_kw_macro_2015`.
- compiletest auxiliary directives: `aux-build:edition-kw-macro-2015.rs`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2015`, `aux-build:edition-kw-macro-2015.rs`.
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 28 line(s), so review should focus on the local regression rather than broad project behavior.
