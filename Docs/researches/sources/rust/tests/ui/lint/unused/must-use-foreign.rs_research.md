# Research: sources/rust/tests/ui/lint/unused/must-use-foreign.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `must use foreign`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `async_main`, `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `async` functions/blocks.

## Dependencies
extern crates `must_use_foreign`; imports `must_use_foreign::Manager`; test directives `aux-build:must-use-foreign.rs`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. External crate declarations create cross-crate boundaries for lint, macro, or LTO behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Changing compile flags, revisions, or auxiliary build directives can silently change which compiler phase is exercised. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: edition:2021; aux-build:must-use-foreign.rs; check-pass. no inline diagnostic annotations in this source. edition-sensitive: edition:2021.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`.
