# Research: sources/rust/src/tools/clippy/tests/ui/let_underscore_must_use.rs

## Purpose
This fixture covers `let_underscore_must_use` for ignored `#[must_use]` functions, methods, types, trait methods, and allowed/negative paths.

## Important APIs/Data Structures
Primary lint surface: `clippy::let_underscore_must_use`, `clippy::unnecessary_wraps`. Functions include `f`, `g`, `l`, `h`, `k`, `p`, `a`, `main`. Types include structs `Foo`, `S`, `T`, enums none, and traits `Trait`. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 1); iteration constructs (`for` 1, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
122 source lines; lint attributes mention `clippy::let_underscore_must_use`, `clippy::unnecessary_wraps`; no special compiletest directive beyond inline lint attributes.
