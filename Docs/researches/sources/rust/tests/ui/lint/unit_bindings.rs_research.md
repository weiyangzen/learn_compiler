# Research: sources/rust/tests/ui/lint/unit_bindings.rs

## Purpose
Validates a focused compiler lint scenario and its diagnostics in the Rust UI test harness. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `unit bindings`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `ty_param_check`, `main`; macros `expands_to_sus`; lint attributes `allow(unused)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `if`/`else` branches.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: revisions: default_level deny_level; [default_level] check-pass (`unit_bindings` is currently allow-by-default). no inline diagnostic annotations in this source. revisioned test: revisions: default_level deny_level.

## Source-Derived Notes
- Notable comments: ! Basic checks for `unit_bindings` lint. | ! | ! The `unit_bindings` lint tries to detect cases like `let list = list.sort()`. The lint will.
- Lint/topic tokens seen in source: `unit_bindings`, `unused`, `_level`, `ing`.
- Macro calls present: `foo`, `macro_rules`, `expands_to_sus`.
