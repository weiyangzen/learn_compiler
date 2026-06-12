# Research: sources/rust/tests/ui/rustdoc/doc_keyword.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `doc-keyword`. Source comments summarize the scenario as: Regression test for the ICE described in #83512.. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `foo`
- trait `Foo`
- Attributes present: `#![crate_type = "lib"]`, `#![feature(rustdoc_internals)]`, `#![doc(keyword = "match")]`, `#[doc(keyword = "match")] //~ ERROR `#[doc(keyword = "...")]`, `#[doc(keyword = "match")]`, `#[doc(keyword = "tadam")]`.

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
- Inline diagnostic expectation markers: 5.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#![feature(rustdoc_internals)]`, `#![doc(keyword = "match")]`, `#[doc(keyword = "match")] //~ ERROR `#[doc(keyword = "...")]`, `#[doc(keyword = "match")]`, `#[doc(keyword = "tadam")]`.
- Source size: 23 line(s), 646 byte(s), from the listed file only.
