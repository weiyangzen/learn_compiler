# Research: sources/rust/src/tools/clippy/tests/ui/manual_pattern_char_comparison.rs

## Purpose
This fixture tests Clippy recognition of `manual_pattern_char_comparison` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_pattern_char_comparison`. Functions include `find`, `main`, `msrv_1_57`, `msrv_1_58`. Types include structs `NotStr`, enums none, and traits none. Macros defined here: `m`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 1); pattern matching (`match` count 1); macro invocations and macro-generated spans (7 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
71 source lines; lint attributes mention `clippy::manual_pattern_char_comparison`; no special compiletest directive beyond inline lint attributes.
