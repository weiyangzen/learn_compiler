# Research: sources/valgrind/none/tests/x86-solaris/cet_nops_fs.c

## Purpose
Exercises x86 instruction decoding of CET/NOP-like byte sequences with FS segment prefix on Solaris.

## Important APIs/Data Structures
The file is a corpus of inline `.byte` assembly using FS prefix `0x64`, optional prefixes, ModRM/SIB/displacement variants, and opcode families `0f 19`, `0f 1d`, and `0f 1e`.

## Control Flow
`main` prints a start line and executes every encoded instruction, relying on normal completion as the assertion.

## Dependencies
Depends on Solaris x86 32-bit build support and Valgrind decoding of these instructions.

## Integration Points
Integrates with cross-OS CET/NOP decoder coverage for prefixed x86 instructions.

## Risks
Architecture and assembler support are the main limits. The test intentionally has no state verification beyond not faulting.

## Test/Build Signals
Expected stdout starts with the FS-prefix start message and the process exits normally.
