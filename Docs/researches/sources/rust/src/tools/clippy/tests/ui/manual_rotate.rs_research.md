# Research: sources/rust/src/tools/clippy/tests/ui/manual_rotate.rs

## Purpose
This fixture tests Clippy recognition of `manual_rotate` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_rotate`. Functions include `main`, `issue13028`, `wrongly_unmangled_macros`. Types include structs `Wrapper`, enums none, and traits none. Macros defined here: `test_expr`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; macro invocations and macro-generated spans (5 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
86 source lines; lint attributes mention `clippy::manual_rotate`; no special compiletest directive beyond inline lint attributes.
