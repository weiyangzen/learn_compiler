# Research: sources/rust/tests/ui/self/arbitrary_self_types_generic_receiver.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-generic-receiver`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `PtrA`
- struct `PtrB`
- trait `SomePtr`
- struct `Content`
- impl block
- fn `main`
- Attributes present: `#![feature(arbitrary_self_types)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 5.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types)]`.
- Source size: 50 line(s), 1136 byte(s), from the listed file only.
