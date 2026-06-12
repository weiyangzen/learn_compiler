# Research: sources/rust/tests/ui/lint/semicolon-in-expressions-from-macros/foreign-crate.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `foreign crate`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
extern crates `foreign_crate`; test directives `aux-build:foreign-crate.rs`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: aux-build:foreign-crate.rs; check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Test that we do not lint for a macro in a foreign crate.
- Lint/topic tokens seen in source: `semicolon_in_expressions_from_macros`.
- Macro calls present: `my_macro`.
