# Research: sources/rust/src/tools/clippy/tests/ui/manual_let_else_match.rs

## Purpose
This fixture tests Clippy recognition of `manual_let_else_match` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::collapsible_else_if`, `clippy::let_unit_value`, `clippy::manual_let_else`, `clippy::redundant_at_rest_pattern`, `clippy::single_match`, `clippy::single_match_else`. Functions include `f`, `g`, `h`, `build_enum`, `main`, `fire`, `not_fire`, `issue11579`, plus 3 more. Types include structs `Issue9939`, `Issue9939b`, `A`, enums `Variant`, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 3); pattern matching (`match` count 30); iteration constructs (`for` 2, `while` 0, `loop` 1); macro invocations and macro-generated spans (19 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
269 source lines; lint attributes mention `clippy::collapsible_else_if`, `clippy::let_unit_value`, `clippy::manual_let_else`, `clippy::redundant_at_rest_pattern`, `clippy::single_match`, `clippy::single_match_else`; no special compiletest directive beyond inline lint attributes.
