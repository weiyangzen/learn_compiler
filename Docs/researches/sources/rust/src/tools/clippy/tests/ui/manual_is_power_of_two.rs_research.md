# Research: sources/rust/src/tools/clippy/tests/ui/manual_is_power_of_two.rs

## Purpose
This fixture tests Clippy recognition of `manual_is_power_of_two` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_is_power_of_two`, `clippy::precedence`. Functions include `main`, `low_msrv`, `high_msrv`, `wrongly_unmangled_macros`. Types include structs none, enums none, and traits none. Macros defined here: `binop`, `test_val`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 1, `while` 0, `loop` 0); macro invocations and macro-generated spans (4 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
72 source lines; lint attributes mention `clippy::manual_is_power_of_two`, `clippy::precedence`; no special compiletest directive beyond inline lint attributes.
