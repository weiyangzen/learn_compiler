# Research: sources/rust/src/tools/clippy/tests/ui/manual_noop_waker.rs

## Purpose
This fixture tests Clippy recognition of `manual_noop_waker` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_noop_waker`. Functions include `wake`, `wake_by_ref`. Types include structs `PartialWaker`, `MyWakerPartial`, `CustomWaker`, enums none, and traits `CustomWake`, `Wake`. Macros defined here: none.

## Control Flow
iteration constructs (`for` 6, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::sync::Arc`, `std::task::Wake`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement.

## Test/Build Signals
65 source lines; lint attributes mention `clippy::manual_noop_waker`; no special compiletest directive beyond inline lint attributes.
