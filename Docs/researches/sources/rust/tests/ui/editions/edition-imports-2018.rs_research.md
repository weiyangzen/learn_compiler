# Research: sources/rust/tests/ui/editions/edition-imports-2018.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-imports-2018.rs` (edition imports 2018). It carries expected diagnostics such as `ERROR cannot glob-import all possible crates`.

## Important APIs/Data Structures
- Types/traits/unions: `Path`.
- Functions/methods: `check`, `main`.
- Attributes/directives in code: `macro_use`.
- Expected diagnostics: `ERROR cannot glob-import all possible crates`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `edition_imports_2015`.
- compiletest auxiliary directives: `aux-build:edition-imports-2015.rs`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2018`, `aux-build:edition-imports-2015.rs`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 27 line(s), so review should focus on the local regression rather than broad project behavior.
