# Research: sources/rust/tests/ui/rustdoc/renamed-features-rustdoc_internals.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `renamed-features-rustdoc-internals`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `foo`
- Attributes present: `#![feature(doc_keyword)]`, `#![feature(doc_primitive)]`, `#![crate_type = "lib"]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- rustdoc diagnostics can shift when attribute validation, feature gates, or rendered documentation collection changes.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 2.
- Crate/item attributes influencing the build: `#![feature(doc_keyword)]`, `#![feature(doc_primitive)]`, `#![crate_type = "lib"]`.
- Source size: 5 line(s), 112 byte(s), from the listed file only.
