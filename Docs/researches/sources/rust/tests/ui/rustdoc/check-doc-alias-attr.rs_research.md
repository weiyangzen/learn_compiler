# Research: sources/rust/tests/ui/rustdoc/check-doc-alias-attr.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `check-doc-alias-attr`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Bar`
- struct `Foo`
- struct `Foo2`
- Attributes present: `#![crate_type = "lib"]`, `#[doc(alias = "foo")]`, `#[doc(alias("bar", "baz"))]`, `#[doc(alias)]`, `#[doc(alias = 0)]`, `#[doc(alias = "\"")]`, `#[doc(alias = "\n")]`, `#[doc(alias = "\t")]`, `#[doc(alias = " hello")]`, `#[doc(alias = "hello ")]`, `#[doc(alias = "")]`, `#[doc(alias(0))]`, plus 6 more.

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
- Inline diagnostic expectation markers: 17.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#[doc(alias = "foo")]`, `#[doc(alias("bar", "baz"))]`, `#[doc(alias)]`, `#[doc(alias = 0)]`, `#[doc(alias = "\"")]`, `#[doc(alias = "\n")]`, `#[doc(alias = "\t")]`, `#[doc(alias = " hello")]`, `#[doc(alias = "hello ")]`, plus 8 more.
- Source size: 28 line(s), 657 byte(s), from the listed file only.
