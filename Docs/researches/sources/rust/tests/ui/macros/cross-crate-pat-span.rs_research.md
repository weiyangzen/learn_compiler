# Research: sources/rust/tests/ui/macros/cross-crate-pat-span.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `cross crate pat span`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
extern crates `foreign_crate_macro_pat`; test directives `aux-build: foreign-crate-macro-pat.rs`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: edition:2021; check-pass; aux-build: foreign-crate-macro-pat.rs. no inline diagnostic annotations in this source. edition-sensitive: edition:2021.

## Source-Derived Notes
- Notable comments: Tests that the edition of the foreign crate is used | when determining the behavior of the `:pat` matcher..
- Macro calls present: `custom_matches`.
