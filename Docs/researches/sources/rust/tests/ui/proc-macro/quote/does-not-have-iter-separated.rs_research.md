# Research: sources/rust/tests/ui/proc-macro/quote/does-not-have-iter-separated.rs
## Purpose
This file is a proc-macro UI regression test for `does not have iter separated`. It exercises procedural macro token handling; depends on unstable feature gates.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate proc_macro;`
- imports `use proc_macro::quote;`
- attribute `#![feature(proc_macro_quote)]`

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Inline diagnostic expectation: `quote!($(a b),*); //~ ERROR mismatched types`
- Source size: 9 lines; non-comment Rust tokens are present in this listed file only.
