# Research: sources/rust/src/tools/clippy/tests/ui/let_underscore_lock.rs

## Purpose
This fixture checks `let_underscore_lock` for immediately dropped standard and parking_lot mutex/rwlock guards, including uplifted drop cases.

## Important APIs/Data Structures
Primary lint surface: `clippy::let_underscore_lock`. Functions include `main`, `uplifted`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `parking_lot::lock_api::RawMutex`, `parking_lot::{Mutex, RwLock}`, `extern crate parking_lot`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
45 source lines; lint attributes mention `clippy::let_underscore_lock`; no special compiletest directive beyond inline lint attributes.
