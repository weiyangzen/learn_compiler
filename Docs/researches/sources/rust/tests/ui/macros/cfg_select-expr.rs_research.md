# Research: sources/rust/tests/ui/macros/cfg_select-expr.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. The source is expected to compile and run successfully. The filename topic is `cfg select expr`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; macros `foo`; lint attributes `allow(unreachable_cfg_select_predicates)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `panic!` calls.

## Dependencies
feature gates or feature-like attributes `cfg_select`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: run-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`, `unreachable_cfg_select_predicates`, `non_snake_case`.
- Macro calls present: `macro_rules`, `cfg_select`, `n`, `panic`, `foo`, `BAR`, `baz`, `quux`, `assert`.
