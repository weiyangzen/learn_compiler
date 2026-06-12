# Research: sources/rust/tests/ui/lint/unknown-lints/allow-in-other-module.rs

## Purpose
Checks `unknown_lints` behavior across command-line levels, inline attributes, unstable lint names, and diagnostic suggestions. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `allow in other module`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `m`, `main`; modules `other`, `mm`; lint attributes `allow(unknown_lints)`, `allow(dead_code)`, `allow(not_a_real_lint)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: Tests that the unknown_lints lint doesn't fire for an unknown lint loaded from a separate file. | The key part is that the stderr output should be empty. | Reported in https://github.com/rust-lang/rust/issues/84936.
- Lint/topic tokens seen in source: `unknown_lints`, `dead_code`, `ing`, `not_a_real_lint`.
