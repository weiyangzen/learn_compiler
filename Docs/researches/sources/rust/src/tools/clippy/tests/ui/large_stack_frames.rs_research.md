# Research: sources/rust/src/tools/clippy/tests/ui/large_stack_frames.rs

## Purpose
This fixture checks `large_stack_frames` diagnostics for functions whose local arrays, arguments, returns, closures, or defaults create oversized stack frames.

## Important APIs/Data Structures
Primary lint surface: `clippy::large_stack_frames`. Functions include `generic`, `default`, `many_small_arrays`, `large_return_value`, `large_fn_arg`, `has_large_closure`, `main`. Types include structs `ArrayDefault`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 1, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::hint::black_box`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
53 source lines; lint attributes mention `clippy::large_stack_frames`; stderr normalization directives present.
