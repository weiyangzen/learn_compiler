# Research: sources/rust/tests/ui/sanitizer/inline-always-sanitize.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `inline-always-sanitize`. In compiletest terms, it is expected to type-check/compile without diagnostics; it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- fn `x`
- fn `main`
- Attributes present: `#![feature(sanitize)]`, `#[inline(always)]`, `#[sanitize(address = "off")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `check-pass`.
- Inline diagnostic expectation markers: 3.
- Crate/item attributes influencing the build: `#![feature(sanitize)]`, `#[inline(always)]`, `#[sanitize(address = "off")]`.
- Source size: 15 line(s), 246 byte(s), from the listed file only.
