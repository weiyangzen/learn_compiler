# Research: sources/rust/tests/ui/editions/edition-imports-virtual-2015-ambiguity.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-imports-virtual-2015-ambiguity.rs` (edition imports virtual 2015 ambiguity).

## Important APIs/Data Structures
- Types/traits/unions: `Path`, `Ambiguous`.
- Functions/methods: `check`, `main`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.

## Dependencies
- compiletest auxiliary directives: `aux-build:edition-imports-2015.rs`.
- compile flags from the source header: `compile-flags:--extern edition_imports_2015`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `check-pass`, `edition:2018`, `compile-flags:--extern edition_imports_2015`, `aux-build:edition-imports-2015.rs`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 20 line(s), so review should focus on the local regression rather than broad project behavior.
