# Research: sources/rust/tests/ui/editions/unsafe-attr-edition-span.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `unsafe-attr-edition-span.rs` (unsafe attr edition span).

## Important APIs/Data Structures
- Constants/statics: `static TEST_OUTSIDE`, `static TEST`.
- Attributes/directives in code: `no_mangle`, `#![crate_type]`.

## Control Flow
- The test is primarily item-level: parser, name resolution, type checking, linting, or metadata generation is the observable flow.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `revisions: e2015 e2018 e2021 e2024`, `[e2018] edition:2018`, `[e2021] edition:2021`, `[e2024] edition:2024`, `[e2015] check-pass`, `[e2018] check-pass`, `[e2021] check-pass`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 27 line(s), so review should focus on the local regression rather than broad project behavior.
