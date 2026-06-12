# Research: sources/valgrind/none/tests/amd64-linux/cet_nops_gs.c

## Purpose
Tests AMD64 Linux handling of CET-style NOP byte sequences using the GS segment prefix.

## Important APIs/Data Structures
Uses inline `.byte` assembly in `main` to emit GS-prefixed variants. The instruction families and addressing forms mirror the FS-prefix test but use prefix byte `0x65`.

## Control Flow
Execution is linear: print a GS-prefix start marker, flush stdout, execute the emitted instruction stream, print `done`, and exit zero.

## Dependencies
Depends on AMD64 Linux, inline assembly support, Valgrind/VEX AMD64 decoder coverage, and CPU behavior for the encoded no-op forms.

## Integration Points
Registered by `amd64-linux/Makefile.am` and validated with `cet_nops_gs.stdout.exp`. Complements `cet_nops_fs.c` by covering the other segment prefix used in AMD64 thread-local or system contexts.

## Risks
Any single malformed byte sequence can terminate the test early. Because the file is generated-style, manual edits are prone to duplicated or missing coverage.

## Test/Build Signals
Success is a clean run with stdout ending in `done`. Decode failures, unexpected signals, or stderr differences are regression signals.
