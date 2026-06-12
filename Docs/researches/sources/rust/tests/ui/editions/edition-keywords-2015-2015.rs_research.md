# Research: sources/rust/tests/ui/editions/edition-keywords-2015-2015.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-keywords-2015-2015.rs` (edition keywords 2015 2015).

## Important APIs/Data Structures
- Functions/methods: `check_async`, `main`.
- Attributes/directives in code: `macro_use`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.

## Dependencies
- declares extern crates `edition_kw_macro_2015`.
- compiletest auxiliary directives: `aux-build:edition-kw-macro-2015.rs`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`, `edition:2015`, `aux-build:edition-kw-macro-2015.rs`.
- A successful compile and run is the main pass signal.
- The source has 38 line(s), so review should focus on the local regression rather than broad project behavior.
