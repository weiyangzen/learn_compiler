# Research: sources/valgrind/none/tests/x86-linux/cet_nops_fs.c

## Purpose
Exercises Valgrind x86 decoding of CET/NOP-like byte sequences with the FS segment prefix on Linux.

## Important APIs/Data Structures
The important constructs are many inline `.byte` statements using FS prefix `0x64`, optional `0x66`, `0xf2`, `0xf3` prefixes, and NOP/CET opcode families.

## Control Flow
`main` prints a start line and executes the full corpus of FS-prefixed encodings.

## Dependencies
Depends on 32-bit x86 assembler support and Valgrind decoder support for these byte streams.

## Integration Points
Integrates with Linux x86 instruction-decoder regression coverage.

## Risks
Native execution can be CPU-dependent. The test has no semantic assertions beyond not trapping.

## Test/Build Signals
Expected stdout starts `start testing FS prefix ..` and the program exits normally.
