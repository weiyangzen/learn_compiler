# Research: sources/rust/tests/ui/editions/edition-imports-virtual-2015-gated.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-imports-virtual-2015-gated.rs` (edition imports virtual 2015 gated). It carries expected diagnostics such as `ERROR unresolved import `E``.

## Important APIs/Data Structures
- Functions/methods: `main`.
- Attributes/directives in code: `macro_use`.
- Expected diagnostics: `ERROR unresolved import `E``.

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
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
