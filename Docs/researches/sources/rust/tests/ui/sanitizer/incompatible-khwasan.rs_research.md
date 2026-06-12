# Research: sources/rust/tests/ui/sanitizer/incompatible-khwasan.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `incompatible-khwasan`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- No named Rust API/data item is declared; the file is directive-driven or data-only.
- Attributes present: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.

## Control Flow
- The file has minimal executable structure; its value is in directives, attributes, or textual content consumed by the UI harness.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z sanitizer=kernel-hwaddress -Z sanitizer=kernel-address --target aarch64-unknown-none`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Z sanitizer=kernel-hwaddress -Z sanitizer=kernel-address --target aarch64-unknown-none`, `needs-llvm-components: aarch64`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.
- Platform/configuration tokens seen in source: `aarch64`.
- Source size: 9 line(s), 306 byte(s), from the listed file only.
