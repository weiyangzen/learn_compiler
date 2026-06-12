# Research: sources/rust/tests/ui/self/arbitrary_self_types_raw_pointer_trait.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-raw-pointer-trait`. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- trait `Foo`
- impl block
- impl block
- fn `main`
- Attributes present: `#![feature(arbitrary_self_types_pointers)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::ptr`.
- Notable library paths referenced: `std::ptr`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.

## Test/Build Signals
- Compiletest directives observed: `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types_pointers)]`.
- Source size: 61 line(s), 1712 byte(s), from the listed file only.
