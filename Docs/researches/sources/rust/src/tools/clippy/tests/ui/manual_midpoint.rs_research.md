# Research: sources/rust/src/tools/clippy/tests/ui/manual_midpoint.rs

## Purpose
This fixture tests Clippy recognition of `manual_midpoint` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_midpoint`. Functions include `older_msrv`, `main`, `older_signed_midpoint`, `signed_midpoint`. Types include structs none, enums none, and traits none. Macros defined here: `mac`, `add`, `two`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 3); macro invocations and macro-generated spans (5 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
74 source lines; lint attributes mention `clippy::manual_midpoint`; no special compiletest directive beyond inline lint attributes.
