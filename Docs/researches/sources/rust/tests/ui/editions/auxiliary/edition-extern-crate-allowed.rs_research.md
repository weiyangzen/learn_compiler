# Research: sources/rust/tests/ui/editions/auxiliary/edition-extern-crate-allowed.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-extern-crate-allowed.rs` (edition extern crate allowed).

## Important APIs/Data Structures
- The file is intentionally small and relies on top-level expressions/items rather than reusable APIs.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 1 line(s), so review should focus on the local regression rather than broad project behavior.
