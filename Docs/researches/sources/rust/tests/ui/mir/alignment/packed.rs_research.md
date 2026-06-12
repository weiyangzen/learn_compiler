# Research: sources/rust/tests/ui/mir/alignment/packed.rs

## Purpose
- This MIR test checks alignment-sensitive place handling, packed-field access, raw pointers, or misaligned borrow diagnostics.
- Source comments emphasize: Test that we can use addr_of! to get the address of a packed member which according to its type is not aligned, but because it is a projection from a packed type is a valid place. Even if ptr0 happens to be aligned by chance, ptr1 is not.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Misaligner`, `then`.
- Type aliases: `is`.
- Uses `std::ptr::addr_of!` to create raw pointers without forming references.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.
- The central path lowers place projections and borrow/address operations, then checks whether an aligned reference or only a raw place is being formed.

## Dependencies
- Standard/core library touchpoints include `std::ptr`.

## Integration Points
- Integrates with MIR place validation and runtime debug checks around alignment-sensitive loads, stores, borrows, and raw addresses.

## Risks
- Alignment tests are target- and optimization-sensitive; packed projections and raw pointers must not accidentally create references before diagnostics or assertions run.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- The compile flags are `-C debug-assertions`, which are part of the behavior under test.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
