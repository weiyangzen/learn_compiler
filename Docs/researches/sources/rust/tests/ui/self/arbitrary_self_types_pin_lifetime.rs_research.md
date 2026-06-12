# Research: sources/rust/tests/ui/self/arbitrary_self_types_pin_lifetime.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-types-pin-lifetime`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- impl block
- type `Alias`
- impl block
- struct `Bar`
- trait `AsyncBufRead`
- struct `Baz`
- impl block
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::pin::Pin`, `std::task::{Context, Poll}`.
- Notable library paths referenced: `std::io`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.

## Test/Build Signals
- Compiletest directives observed: `check-pass`.
- Inline diagnostic expectation markers: 0.
- Source size: 60 line(s), 1471 byte(s), from the listed file only.
