# Research: sources/rust/tests/ui/sanitizer/cfi/normalize-integers-requires-cfi.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `normalize-integers-requires-cfi`. Source comments summarize the scenario as: Verifies that `-Zsanitizer-cfi-normalize-integers` requires `-Zsanitizer=cfi` or `-Zsanitizer=kcfi`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- No named Rust API/data item is declared; the file is directive-driven or data-only.
- Attributes present: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.

## Control Flow
- The file has minimal executable structure; its value is in directives, attributes, or textual content consumed by the UI harness.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Clto -Cno-prepopulate-passes -Ctarget-feature=-crt-static -Zsanitizer-cfi-normalize-integers`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-cfi`, `compile-flags: -Clto -Cno-prepopulate-passes -Ctarget-feature=-crt-static -Zsanitizer-cfi-normalize-integers`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![feature(no_core)]`, `#![no_core]`, `#![no_main]`.
- Source size: 11 line(s), 390 byte(s), from the listed file only.
