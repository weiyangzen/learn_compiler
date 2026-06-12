# Research: sources/valgrind/none/tests/s390x/cvd.c

## Purpose
This file tests s390x `cvd`, converting signed 32-bit binary integers to packed decimal doubleword values. It prints raw packed decimal encodings for representative positive, negative, boundary, and bit-pattern inputs.

## Important APIs/Data Structures
The static `test[]` array contains integers including `0`, `1`, `-1`, signed 32-bit extremes, and patterned values. `hex_to_dec(signed int num)` executes `cvd` into an unsigned long memory-shaped output using the `S` constraint and returns the packed decimal bits.

## Control Flow
`main()` iterates over `test[]`, calls `hex_to_dec()`, and prints each packed result as hexadecimal. There is no internal validation beyond deterministic output comparison.

## Dependencies
It depends only on `<stdio.h>` plus s390x inline assembly support. The instruction is emitted by mnemonic text rather than `opcodes.h`.

## Integration Points
The file integrates into the Valgrind s390x tests as a compact packed-decimal encode regression. Expected stdout captures exact packed decimal nibbles and sign codes.

## Risks
The literal `0x80000000` in a signed int initializer depends on target C conversion behavior but is conventional for this test suite. The helper assumes the compiler accepts the `S` memory constraint for `cvd`.

## Test/Build Signals
Successful runtime prints one hexadecimal packed decimal value per input. Any Valgrind translation error should show up as stdout mismatch against the expected file.
