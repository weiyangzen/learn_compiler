# Research: sources/rust/tests/ui/editions/edition-extern-crate-allowed.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-extern-crate-allowed.rs` (edition extern crate allowed). It carries expected diagnostics such as `WARNING unused extern crate`.

## Important APIs/Data Structures
- Functions/methods: `main`.
- Attributes/directives in code: `#![warn]`.
- Expected diagnostics: `WARNING unused extern crate`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `edition_extern_crate_allowed`.
- compiletest auxiliary directives: `aux-build:edition-extern-crate-allowed.rs`.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build:edition-extern-crate-allowed.rs`, `edition:2015`, `check-pass`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 10 line(s), so review should focus on the local regression rather than broad project behavior.
