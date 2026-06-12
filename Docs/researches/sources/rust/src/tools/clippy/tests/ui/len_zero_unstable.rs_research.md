# Research: sources/rust/src/tools/clippy/tests/ui/len_zero_unstable.rs

## Purpose
This fixture tests `len_zero` with the unstable `exact_size_is_empty` feature on an exact-size iterator chain.

## Important APIs/Data Structures
Primary lint surface: `clippy::len_zero`. Functions include `issue15890`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
straight-line declarations and expressions with little explicit branching. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
requires feature gates `exact_size_is_empty`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
nightly feature gates make behavior sensitive to compiler feature availability.

## Test/Build Signals
7 source lines; lint attributes mention `clippy::len_zero`; no special compiletest directive beyond inline lint attributes.
