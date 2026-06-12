# Research: sources/rust/src/tools/clippy/tests/ui/manual_dangling_ptr.rs

## Purpose
This fixture tests Clippy recognition of `manual_dangling_ptr` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_dangling_ptr`. Functions include `foo`, `main`, `should_not_lint`, `_msrv_1_83`, `_msrv_1_84`, `issue16459`. Types include structs `Empty`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::mem`. requires feature gates `extern_types`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
nightly feature gates make behavior sensitive to compiler feature availability; MSRV-specific cases encode version-sensitive lint enablement.

## Test/Build Signals
56 source lines; lint attributes mention `clippy::manual_dangling_ptr`; no special compiletest directive beyond inline lint attributes.
