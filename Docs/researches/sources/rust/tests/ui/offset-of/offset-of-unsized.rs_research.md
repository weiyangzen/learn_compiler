# Research: sources/rust/tests/ui/offset-of/offset-of-unsized.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: regression test for #112051, not in `offset-of-dst` as the issue is in codegen, and isn't triggered in the presence of typeck errors

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Alpha`, `Beta`, `Gamma`, `S`.
- Traits: `Trait`.
- Type aliases: `Extern`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.

## Dependencies
- Imports include `std::mem::offset_of`.
- Unstable features enabled: `extern_types`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
