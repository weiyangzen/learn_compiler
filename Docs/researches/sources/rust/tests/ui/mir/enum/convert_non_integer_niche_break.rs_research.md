# Research: sources/rust/tests/ui/mir/enum/convert_non_integer_niche_break.rs

## Purpose
- This MIR validity test checks enum layout assumptions, discriminant validity, niche encodings, and debug-assertion behavior for invalid values.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `Bar`.
- Enums: `Mix`, `Nested`.
- Uses `std::mem::transmute` to manufacture raw bit patterns for layout or validity checks.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Unsafe blocks intentionally reach raw pointer, transmute, custom MIR, or packed-field behavior that safe Rust would reject or avoid.
- The program constructs enum values from explicit representations so runtime validity checks can accept valid encodings or reject invalid ones.

## Dependencies
- Standard/core library touchpoints include `std::mem`.

## Integration Points
- Integrates with enum layout validity checks and the debug-assertion runtime that detects invalid scalar or niche values.

## Risks
- Enum validity depends on layout and niche rules; debug assertions and transmute behavior must match the exact encoding chosen in the test.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- `//@ run-crash` expects the compiled program to abort or panic with the specified runtime error pattern.
- The compile flags are `-C debug-assertions`, which are part of the behavior under test.
- Runtime or compiler stderr must contain error pattern(s): `trying to construct an enum from an invalid value 0x5`.
