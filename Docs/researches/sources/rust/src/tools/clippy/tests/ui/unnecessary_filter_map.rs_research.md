# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_filter_map.rs

## Purpose
Clippy UI regression fixture for `redundant_closure`. The file is 168 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `redundant_closure`.
- Crate attributes/directives include: `allow(clippy::redundant_closure)`.
- Functions: `main`, `filter_map_none_changes_item_type`, `severity`, `foo`, `send_response`, `on_error_warn`, `consume`, `filter_owned`, `issue11260`.
- Types and traits: `ServerError`, `S`, `PendingRequest`, `Node`, `Signature`, `Severity`, `Value`.
- Modules/macros: `comment_483920107`, `comment_611006622`, `comment_621925270`, `comment_1052978898`.
- Method-call surface under test includes: `filter_map`, `into_iter`, `chars`, `severity`, `push`, `collect`, `drain`, `send_response`, `on_error_warn`, `map`, `consume`, `then_some`.
- Macro-call surface includes: `vec`, `println`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `filter_map_none_changes_item_type`, `severity`, `foo`, `send_response`, `on_error_warn`, and 3 more isolate individual cases; modules `comment_483920107`, `comment_611006622`, `comment_621925270`, `comment_1052978898` group issue regressions or special environments.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 6 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
