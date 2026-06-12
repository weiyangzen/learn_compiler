# Research: sources/valgrind/none/tests/s390x/opcodes.h

## Purpose
`opcodes.h` is a shared macro library for emitting s390x instructions as assembler strings, especially instructions requiring newer facilities or older-binutils compatibility.

## Important APIs/Data Structures
It defines generic format encoders such as `RIL_RI`, `RIE_RRI0`, `RRF_R0RR2`, `SIY_IRD`, `RXY_RRRD`, `RRE_RR`, and many mnemonic-specific macros like `FLOGR`, `ECAG`, `ICY`, `IIHF`, and conversion/vector-related encodings.

## Control Flow
There is no runtime control flow. Macros stringify hexadecimal fields into `.short` and `.long` directives suitable for embedding in GCC extended assembly.

## Dependencies
It depends only on C preprocessor stringification and assembler support for `.short`/`.long` directives. Consumers supply field values in hexadecimal notation without `0x`.

## Integration Points
Many tests in this file set include it to avoid relying on assembler mnemonic support for newer s390x instructions.

## Risks
Macro argument order must match architecture field order. Since macros emit raw bytes, wrong values can compile and run while testing the wrong instruction.

## Test/Build Signals
There is no standalone build target. Consumer tests validate it indirectly when emitted instructions assemble and produce expected output.
