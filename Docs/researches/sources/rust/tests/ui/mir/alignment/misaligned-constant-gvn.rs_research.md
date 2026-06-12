# Research: sources/rust/tests/ui/mir/alignment/misaligned-constant-gvn.rs

## Purpose
- This MIR test checks alignment-sensitive place handling, packed-field access, raw pointers, or misaligned borrow diagnostics.

## Important APIs/Data Structures
- Functions: `main`.
- Uses `std::mem::transmute` to manufacture raw bit patterns for layout or validity checks.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.
- The central path lowers place projections and borrow/address operations, then checks whether an aligned reference or only a raw place is being formed.

## Dependencies
- Standard/core library touchpoints include `std::mem`, `Option`.

## Integration Points
- Integrates with MIR place validation and runtime debug checks around alignment-sensitive loads, stores, borrows, and raw addresses.

## Risks
- Alignment tests are target- and optimization-sensitive; packed projections and raw pointers must not accidentally create references before diagnostics or assertions run.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
- The compile flags are `-Zmir-opt-level=0 -Zmir-enable-passes=+GVN`, which are part of the behavior under test.
