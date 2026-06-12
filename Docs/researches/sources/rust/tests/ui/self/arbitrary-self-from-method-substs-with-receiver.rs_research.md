# Research: sources/rust/tests/ui/self/arbitrary-self-from-method-substs-with-receiver.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-from-method-substs-with-receiver`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `SmartPtr`
- struct `Foo`
- impl block
- fn `main`
- Attributes present: `#![feature(arbitrary_self_types)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::ops::{Receiver, Deref}`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- No `//@` compiletest directives are present in this file.
- Inline diagnostic expectation markers: 8.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types)]`.
- Source size: 64 line(s), 1701 byte(s), from the listed file only.
