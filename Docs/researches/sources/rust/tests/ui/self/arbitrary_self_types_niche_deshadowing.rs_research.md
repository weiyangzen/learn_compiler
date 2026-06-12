# Research: sources/rust/tests/ui/self/arbitrary_self_types_niche_deshadowing.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-niche-deshadowing`. Source comments summarize the scenario as: In general we try to detect cases where a method in a smart pointer "shadows" a method in the referent (in this test, A). This method "shadows" the 'n' method in the inner type A. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- struct `A`
- impl block
- struct `SmartPtr`
- struct `SmartPtr2`
- fn `main`
- Attributes present: `#![allow(dead_code)]`, `#![allow(incomplete_features)]`, `#![feature(arbitrary_self_types)]`, `#![feature(arbitrary_self_types_pointers)]`, `#![feature(pin_ergonomics)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::pin::Pin`, `std::pin::pin`, `std::marker::PhantomData`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.

## Test/Build Signals
- Compiletest directives observed: `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![allow(dead_code)]`, `#![allow(incomplete_features)]`, `#![feature(arbitrary_self_types)]`, `#![feature(arbitrary_self_types_pointers)]`, `#![feature(pin_ergonomics)]`.
- Source size: 63 line(s), 1816 byte(s), from the listed file only.
