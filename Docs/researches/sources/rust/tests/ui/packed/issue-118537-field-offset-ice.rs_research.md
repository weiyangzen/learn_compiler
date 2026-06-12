# Research: sources/rust/tests/ui/packed/issue-118537-field-offset-ice.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: We can't unsize via a generic type since then we get the error that packed structs with unsized tail don't work if the tail might need dropping.

## Important APIs/Data Structures
- Functions: `unsize`, `main`.
- Structs: `Slice`, `PackedSized`, `PackedUnsized`.
- Impl blocks under test: `impl PackedSized`.
- Uses `std::ptr::addr_of!` to create raw pointers without forming references.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.

## Dependencies
- Imports include `std::mem`.
- Unstable features enabled: `layout_for_ptr`.
- Standard/core library touchpoints include `std::mem`, `std::ptr`.

## Integration Points


## Risks
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
