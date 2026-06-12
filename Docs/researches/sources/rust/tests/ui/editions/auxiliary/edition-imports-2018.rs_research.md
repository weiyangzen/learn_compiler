# Research: sources/rust/tests/ui/editions/auxiliary/edition-imports-2018.rs

## Purpose
This UI test covers edition-specific parsing, name resolution, keyword handling, migration lints, or compatibility behavior. The file-specific focus is `edition-imports-2018.rs` (edition imports 2018).

## Important APIs/Data Structures
- Functions/methods: `check_absolute`.
- Macros: `gen_imports`, `gen_glob`.
- Attributes/directives in code: `macro_export`.

## Control Flow
- The flow is organized through helper functions such as `check_absolute`, with compiletest invoking the crate as directed by the header annotations.

## Dependencies
- imports `import::Path`, `std::collections::LinkedList`, `*`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates edition configuration, parser and resolver behavior, macro expansion across editions, lint levels, and migration diagnostics.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- edition tests are intentionally sensitive to parser/resolver differences across editions.

## Test/Build Signals
- Compiletest directives visible in the source: `edition:2018`.
- A successful compile, expected compile failure, or lint emission is determined by the source directives and inline annotations.
- The source has 17 line(s), so review should focus on the local regression rather than broad project behavior.
