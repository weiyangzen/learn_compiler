# Research: sources/rust-clippy/tests/ui/useless_conversion.rs

## Purpose
Large coverage file for redundant `From::from`, `.into()`, `.into_iter()`, direct conversion adapters, and iterator conversions that preserve the same type.

## Important APIs/Data Structures
Primary lint: `clippy::useless_conversion`. Defines generic conversion helpers, `ControlFlow`, custom iterator `CopiableCounter`, const iterators, array iterators, helper traits, `Foo<const C: char>`, and modules for regression issues.

## Control Flow
Top-level helpers and `main` trigger same-type conversions. Later functions cover function arguments, for-loops, trait bounds, map/map_err adapters, generic arrays, range exceptions, macros, async, and question-mark contexts.

## Dependencies
Uses `std::ops::ControlFlow`, iterator traits, `std::fs`, `Path`, const generics, and many Clippy lint interactions.

## Integration Points
Stresses type inference, trait obligations, method receiver adjustment, for-loop desugaring, exact-size bounds, and migration-sensitive range syntax.

## Risks
A naive fix can break generic trait bounds, copy iterator semantics, type aliases, range migration behavior, or cached inference around `?`.

## Test/Build Signals
`deny(clippy::useless_conversion)` means all marked diagnostics must appear and unmarked regressions must compile cleanly.
