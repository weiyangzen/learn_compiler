# Research: sources/rust/tests/ui/mir/alignment/borrow_misaligned_field_projection.rs

## Purpose
- This MIR test checks alignment-sensitive place handling, packed-field access, raw pointers, or misaligned borrow diagnostics.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Misalignment`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.
- The central path lowers place projections and borrow/address operations, then checks whether an aligned reference or only a raw place is being formed.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with MIR place validation and runtime debug checks around alignment-sensitive loads, stores, borrows, and raw addresses.

## Risks
- Alignment tests are target- and optimization-sensitive; packed projections and raw pointers must not accidentally create references before diagnostics or assertions run.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ run-crash` expects the compiled program to abort or panic with the specified runtime error pattern.
- The compile flags are `-C debug-assertions`, which are part of the behavior under test.
- Target or environment filters constrain where this test is meaningful: `//@ ignore-i686-pc-windows-msvc: #112480`.
- Runtime or compiler stderr must contain error pattern(s): `misaligned pointer dereference: address must be a multiple of 0x4 b...`.
