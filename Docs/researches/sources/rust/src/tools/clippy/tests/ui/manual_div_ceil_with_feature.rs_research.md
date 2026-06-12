# Research: sources/rust/src/tools/clippy/tests/ui/manual_div_ceil_with_feature.rs

## Purpose
This fixture tests Clippy recognition of `manual_div_ceil` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_div_ceil`. Functions include `main`, `issue_13843`, `issue_13950`, `next_multiple_of`, `issue_16219`. Types include structs `MyStruct`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
requires feature gates `int_roundings`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
nightly feature gates make behavior sensitive to compiler feature availability.

## Test/Build Signals
115 source lines; lint attributes mention `clippy::manual_div_ceil`; no special compiletest directive beyond inline lint attributes.
