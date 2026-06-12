# Research: sources/valgrind/none/tests/amd64-solaris/cet_nops_fs.c

## Purpose
Validates AMD64 Solaris handling of CET-style NOP encodings with the FS segment prefix.

## Important APIs/Data Structures
The file contains `main`, stdout markers, and a long list of volatile inline `.byte` assembly statements. It emits FS-prefixed opcode families `0f 19`, `0f 1d`, `0f 1e`, and `0f 1f` with multiple prefix and addressing combinations.

## Control Flow
The program prints a start message, executes all byte sequences sequentially, prints `done`, and returns zero if all sequences are accepted.

## Dependencies
Depends on Solaris AMD64 execution semantics, compiler inline assembly, Valgrind/VEX decoding of the byte patterns, and 64-bit build flags from the local Makefile.

## Integration Points
Built by `amd64-solaris/Makefile.am` and checked by `cet_nops_fs.vgtest` with expected stdout.

## Risks
The test is sensitive to decoder support for reserved or newly defined encodings. Repetitive byte lists are hard to maintain by hand.

## Test/Build Signals
Passing output consists of the FS-prefix start line and `done`. Any decode exception, SIGILL, or unexpected stderr indicates regression.
