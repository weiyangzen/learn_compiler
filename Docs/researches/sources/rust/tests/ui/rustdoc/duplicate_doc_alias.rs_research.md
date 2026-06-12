# Research: sources/rust/tests/ui/rustdoc/duplicate_doc_alias.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `duplicate-doc-alias`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- fn `main`
- Attributes present: `#![deny(unused_attributes)]`, `#[doc(alias = "A")]`, `#[doc(alias = "B")]`, `#[doc(alias("B"))]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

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
- Crate/item attributes influencing the build: `#![deny(unused_attributes)]`, `#[doc(alias = "A")]`, `#[doc(alias = "B")]`, `#[doc(alias("B"))]`.
- Source size: 9 line(s), 158 byte(s), from the listed file only.
