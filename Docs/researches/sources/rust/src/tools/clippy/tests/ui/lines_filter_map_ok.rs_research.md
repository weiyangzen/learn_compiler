# Research: sources/rust/src/tools/clippy/tests/ui/lines_filter_map_ok.rs

## Purpose
This fixture tests `lines_filter_map_ok` for `BufRead::lines()` followed by `filter_map(Result::ok)` or equivalent forms that can loop forever on repeated IO errors.

## Important APIs/Data Structures
Primary lint surface: `clippy::lines_filter_map_ok`, `clippy::map_identity`. Functions include `main`, `msrv_check`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::io::{self, BufRead, BufReader}`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement.

## Test/Build Signals
44 source lines; lint attributes mention `clippy::lines_filter_map_ok`, `clippy::map_identity`; no special compiletest directive beyond inline lint attributes.
