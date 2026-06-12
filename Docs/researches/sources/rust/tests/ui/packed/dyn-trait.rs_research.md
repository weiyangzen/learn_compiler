# Research: sources/rust/tests/ui/packed/dyn-trait.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: When the unsized tail is a `dyn Trait`, its alignments is only dynamically known. This means the packed(2) needs to be applied at runtime: the actual alignment of the field is `min(2, usual_alignment)`. Here we check that we do this right by comparing size, alignment, and field

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Packed`.
- Uses `std::ptr::addr_of!` to create raw pointers without forming references.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.

## Dependencies
- Imports include `std::ptr::addr_of`.
- Standard/core library touchpoints include `std::ptr`.

## Integration Points


## Risks
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
