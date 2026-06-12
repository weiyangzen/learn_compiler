# Research: sources/valgrind/none/tests/x86-linux/cet_nops_gs.c

## Purpose
Exercises Valgrind x86 decoding of CET/NOP-like byte sequences with the GS segment prefix on Linux.

## Important APIs/Data Structures
The important constructs are inline `.byte` statements using GS prefix `0x65` and combinations of operand/repeat prefixes over NOP/CET opcode encodings.

## Control Flow
`main` prints a GS-prefix start line and executes the instruction corpus.

## Dependencies
Depends on 32-bit x86 support and Valgrind instruction decoding for segment-prefixed NOP forms.

## Integration Points
Pairs with the FS-prefix variant to cover both segment override encodings on Linux.

## Risks
The test is architecture-specific and intentionally repetitive. It detects decoder crashes or illegal-instruction behavior, not functional state changes.

## Test/Build Signals
Expected signal is normal exit after the start message.
