# Research: sources/rust/tests/ui/lint/unused-qualifications-global-paths.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `unused qualifications global paths`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `bar`, `main`; lint attributes `deny(unused_qualifications)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Checks that `unused_qualifications` don't fire on explicit global paths. | Issue: <https://github.com/rust-lang/rust/issues/122374>..
- Lint/topic tokens seen in source: `unused`, `unused_qualifications`.
