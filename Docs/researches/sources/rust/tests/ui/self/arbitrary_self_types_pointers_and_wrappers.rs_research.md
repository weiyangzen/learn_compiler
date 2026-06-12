# Research: sources/rust/tests/ui/self/arbitrary_self_types_pointers_and_wrappers.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-pointers-and-wrappers`. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- struct `Ptr`
- struct `CellPtr`
- struct `Wrapper`
- trait `Trait`
- impl block
- fn `main`
- Attributes present: `#![feature(arbitrary_self_types, unsize, coerce_unsized, dispatch_from_dyn)]`, `#![feature(rustc_attrs)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::{ cell::Cell, ops::{Deref, CoerceUnsized, DispatchFromDyn}, marker::Unsize, }`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.

## Test/Build Signals
- Compiletest directives observed: `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types, unsize, coerce_unsized, dispatch_from_dyn)]`, `#![feature(rustc_attrs)]`.
- Source size: 86 line(s), 2183 byte(s), from the listed file only.
