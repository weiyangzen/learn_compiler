# Research: sources/rust/src/tools/clippy/tests/ui/unused_enumerate_index.rs

## Purpose
Clippy UI regression fixture for `map_identity` with supporting coverage for `unused_enumerate_index`, `unused`. The file is 114 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `map_identity`, `unused_enumerate_index`, `unused`.
- Crate attributes/directives include: `allow(unused, clippy::map_identity)`, `warn(clippy::unused_enumerate_index)`.
- Functions: `get_enumerate`, `main`, `enumerate`, `next`, `size_hint`.
- Types and traits: `Dummy1`, `Dummy2`, `Dummy3`.
- Modules/macros: `mac`, `mac2`.
- Method-call surface under test includes: `into_iter`, `enumerate`, `iter`, `next`, `size_hint`, `map`, `copied`.
- Macro-call surface includes: `vec`, `println`, `macro_rules`, `mac`, `mac2`, `assert_eq`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `get_enumerate`, `enumerate`, `next`, `size_hint` isolate individual cases; macros `mac`, `mac2` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::iter::Enumerate`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 8 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
