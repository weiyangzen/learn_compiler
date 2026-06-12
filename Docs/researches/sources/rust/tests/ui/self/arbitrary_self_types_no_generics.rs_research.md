# Research: sources/rust/tests/ui/self/arbitrary_self_types_no_generics.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-no-generics`. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- struct `A`
- impl block
- struct `B`
- impl block
- struct `C`
- struct `D`
- impl block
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

## Test/Build Signals
- Compiletest directives observed: `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(arbitrary_self_types)]`.
- Source size: 32 line(s), 385 byte(s), from the listed file only.
