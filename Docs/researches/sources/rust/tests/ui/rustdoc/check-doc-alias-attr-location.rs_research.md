# Research: sources/rust/tests/ui/rustdoc/check-doc-alias-attr-location.rs
## Purpose
This listed file exercises rustdoc-specific attributes, feature gates, and documentation diagnostics for `check-doc-alias-attr-location`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Bar`
- trait `Foo`
- impl block
- impl block
- Attributes present: `#![crate_type = "lib"]`, `#[doc(alias = "foo")]`, `#[doc(alias = "bar")]`, `#[doc(alias = "const")]`, `#[doc(alias = "foobar")]`, `#[doc(alias = "assoc")]`, `#[doc(alias = "stmt")]`, `#[doc(alias = "expr")]`, `#[doc(alias = "arm")]`.

## Control Flow
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- rustdoc diagnostics can shift when attribute validation, feature gates, or rendered documentation collection changes.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 8.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#[doc(alias = "foo")]`, `#[doc(alias = "bar")]`, `#[doc(alias = "const")]`, `#[doc(alias = "foobar")]`, `#[doc(alias = "assoc")]`, `#[doc(alias = "stmt")]`, `#[doc(alias = "expr")]`, `#[doc(alias = "arm")]`.
- Source size: 35 line(s), 660 byte(s), from the listed file only.
