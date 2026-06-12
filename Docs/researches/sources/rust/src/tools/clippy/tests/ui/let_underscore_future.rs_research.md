# Research: sources/rust/src/tools/clippy/tests/ui/let_underscore_future.rs

## Purpose
This fixture checks the future-specific `let _ = future` pattern where dropping a future immediately should be linted while ordinary side effects are allowed.

## Important APIs/Data Structures
Primary lint surface: none. Functions include `some_async_fn`, `sync_side_effects`, `custom`, `do_something_to_future`, `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::future::Future`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
24 source lines; lint attributes mention none; no special compiletest directive beyond inline lint attributes.
