# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_self_imports.rs

## Purpose
Clippy UI regression fixture for `unnecessary_self_imports` with supporting coverage for `unused_imports`, `dead_code`. The file is 11 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_self_imports`, `unused_imports`, `dead_code`.
- Crate attributes/directives include: `warn(clippy::unnecessary_self_imports)`, `allow(unused_imports, dead_code)`.
- Functions: `main`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::collections::hash_map::{self, *}`
- `std::fs::{self as alias}`
- `std::io::{self, Read}`
- `std::rc::{self}`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 2 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
