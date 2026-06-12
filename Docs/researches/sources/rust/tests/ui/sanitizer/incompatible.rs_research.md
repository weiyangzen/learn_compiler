# Research: sources/rust/tests/ui/sanitizer/incompatible.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `incompatible`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- No named Rust API/data item is declared; the file is directive-driven or data-only.
- Attributes present: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.

## Control Flow
- The file has minimal executable structure; its value is in directives, attributes, or textual content consumed by the UI harness.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z sanitizer=address -Z sanitizer=memory --target x86_64-unknown-linux-gnu`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: -Z sanitizer=address -Z sanitizer=memory --target x86_64-unknown-linux-gnu`, `needs-llvm-components: x86`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.
- Platform/configuration tokens seen in source: `linux`, `x86_64`.
- Source size: 8 line(s), 247 byte(s), from the listed file only.
