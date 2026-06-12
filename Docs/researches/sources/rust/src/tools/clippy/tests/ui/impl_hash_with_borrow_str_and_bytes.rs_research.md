# Research: sources/rust/src/tools/clippy/tests/ui/impl_hash_with_borrow_str_and_bytes.rs

## Purpose
This Clippy UI test fixture exercises Hash implementations that should stay coherent with Borrow forms. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: this is correctly throwing an error for generic with concrete impl; for all 3 types.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::impl_hash_borrow_with_str_and_bytes`.
- Imports/modules used by the fixture: `use std::borrow::Borrow;`, `use std::hash::{Hash, Hasher};`.
- Local data types include `ExampleType`, `ShouldNotRaiseForHash`, `ShouldNotRaiseForBorrow`, `ShouldNotRaiseForHashBorrowStr`, `ShouldNotRaiseForHashBorrowSlice`, `Derived`, `GenericExampleType`, `GenericExampleType2`.
- Implementation blocks cover `Hash for ExampleType`, `Borrow<str> for ExampleType`, `Borrow<[u8]> for ExampleType`, `Hash for ShouldNotRaiseForHash`, `Borrow<str> for ShouldNotRaiseForBorrow`, `Borrow<[u8]> for ShouldNotRaiseForBorrow`, `Hash for ShouldNotRaiseForHashBorrowStr`, `Borrow<str> for ShouldNotRaiseForHashBorrowStr`, `Hash for ShouldNotRaiseForHashBorrowSlice`, `Borrow<[u8]> for ShouldNotRaiseForHashBorrowSlice`.
- Callable entry points and helpers include `hash`, `borrow`.
- Notable macro calls include `todo`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- The fixture is organized around helper functions rather than runtime behavior; compiling the function bodies is enough to exercise the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::borrow::Borrow`, `std::hash::{Hash, Hasher}`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (3 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 136 lines, 115 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::impl_hash_borrow_with_str_and_bytes`.
- Inline annotations provide 3 local diagnostic expectations for stderr comparison.
