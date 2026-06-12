# Research: sources/rust/src/tools/clippy/tests/ui/manual_clamp.rs

## Purpose
This fixture tests Clippy recognition of `manual_clamp` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::if_same_then_else`, `clippy::manual_clamp`, `clippy::needless_match`, `clippy::no_effect`, `clippy::unnecessary_operation`. Functions include `main`, `const_main`, `no_lint`, `dont_tell_me_what_to_do`, `cmp_min_max`, `msrv_1_49`, `msrv_1_50`, `_const`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 104); pattern matching (`match` count 12); iteration constructs (`for` 1, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::cmp::{max as cmp_max, min as cmp_min}`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement.

## Test/Build Signals
554 source lines; lint attributes mention `clippy::if_same_then_else`, `clippy::manual_clamp`, `clippy::needless_match`, `clippy::no_effect`, `clippy::unnecessary_operation`; no special compiletest directive beyond inline lint attributes.
