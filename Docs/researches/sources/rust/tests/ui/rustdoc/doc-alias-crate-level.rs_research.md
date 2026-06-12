# Research: sources/rust/tests/ui/rustdoc/doc-alias-crate-level.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `doc-alias-crate-level`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- Attributes present: `#![crate_type = "lib"]`, `#![doc(alias = "not working!")]`, `#[doc(alias = "shouldn't work!")]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zdeduplicate-diagnostics=no`.

## Risks
- rustdoc diagnostics can shift when attribute validation, feature gates, or rendered documentation collection changes.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Zdeduplicate-diagnostics=no`.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#![doc(alias = "not working!")]`, `#[doc(alias = "shouldn't work!")]`.
- Source size: 8 line(s), 176 byte(s), from the listed file only.
