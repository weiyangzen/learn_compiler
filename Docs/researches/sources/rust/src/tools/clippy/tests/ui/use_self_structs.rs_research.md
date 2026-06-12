# Research: sources/rust/src/tools/clippy/tests/ui/use_self_structs.rs

## Purpose
Clippy UI regression fixture for `use_self` with supporting coverage for `type_complexity`. The file is 134 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `use_self`, `type_complexity`.
- Crate attributes/directives include: `warn(clippy::use_self)`, `allow(clippy::type_complexity)`.
- Functions: `main`.
- Types and traits: `Basic`, `BasicSelf`, `Generic`, `GenericSelf`, `MixedLifetimes`, `ConcreteType`, `ConcreteAndGeneric`, `ConcreteAndGenericSelf`, `Tree`, `TreeSelf`, `TreeMixed`, `Nested`, and 11 more.
- Modules/macros: `recursive_struct`.
- Macro-call surface includes: `macro_rules`, `recursive_struct`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; macros `recursive_struct` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::cell::RefCell`
- `std::rc::{Rc, Weak}`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 12 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
