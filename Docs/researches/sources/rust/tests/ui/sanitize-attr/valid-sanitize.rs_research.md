# Research: sources/rust/tests/ui/sanitize-attr/valid-sanitize.rs
## Purpose
This listed file exercises sanitize attribute validation for `valid-sanitize`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- static `FOO`
- static `BAR`
- type `MyTypeAlias`
- trait `MyTrait`
- impl block
- trait `HasAssocType`
- impl block
- struct `MyStruct`
- impl block
- fn `main`
- Attributes present: `#![feature(sanitize)]`, `#![feature(extern_types)]`, `#![feature(impl_trait_in_assoc_type)]`, `#![warn(unused_attributes)]`, `#![sanitize(address = "off", thread = "on")]`, `#[sanitize(address = "off", thread = "on")]`, `#[sanitize(address = "off")]`, `#[sanitize(thread = "off")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `Tests where the `#[sanitize(..)]` attribute can and cannot be used.`.
- Inline diagnostic expectation markers: 18.
- Crate/item attributes influencing the build: `#![feature(sanitize)]`, `#![feature(extern_types)]`, `#![feature(impl_trait_in_assoc_type)]`, `#![warn(unused_attributes)]`, `#![sanitize(address = "off", thread = "on")]`, `#[sanitize(address = "off", thread = "on")]`, `#[sanitize(address = "off")]`, `#[sanitize(thread = "off")]`.
- Source size: 115 line(s), 3585 byte(s), from the listed file only.
