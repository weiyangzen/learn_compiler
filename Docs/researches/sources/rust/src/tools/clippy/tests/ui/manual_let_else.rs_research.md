# Research: sources/rust/src/tools/clippy/tests/ui/manual_let_else.rs

## Purpose
This fixture tests Clippy recognition of `manual_let_else` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::collapsible_else_if`, `clippy::diverging_sub_expression`, `clippy::let_unit_value`, `clippy::manual_let_else`, `clippy::manual_unwrap_or_default`, `clippy::match_single_binding`, `clippy::needless_ifs`, `clippy::never_loop`, `clippy::single_match`, `clippy::unused_unit`. Functions include `g`, `main`, `fire`, `e`, `not_fire`, `un`, `question_mark`, `issue12337`, plus 4 more. Types include structs `S`, `U`, enums `Variant`, `Uninhabited`, `Foo`, `Bar`, and traits none. Macros defined here: `create_binding_if_some`, `some_or_return`, `create_binding_if_some_nf`, `macro_call`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 66); pattern matching (`match` count 18); iteration constructs (`for` 3, `while` 0, `loop` 10); macro invocations and macro-generated spans (29 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
requires feature gates `try_blocks`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
rustfix is intentionally disabled, so suggestions may overlap or be context-sensitive; nightly feature gates make behavior sensitive to compiler feature availability; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
591 source lines; lint attributes mention `clippy::collapsible_else_if`, `clippy::diverging_sub_expression`, `clippy::let_unit_value`, `clippy::manual_let_else`, `clippy::manual_unwrap_or_default`, `clippy::match_single_binding`, `clippy::needless_ifs`, `clippy::never_loop`, `clippy::single_match`, `clippy::unused_unit`; marked `//@no-rustfix`.
