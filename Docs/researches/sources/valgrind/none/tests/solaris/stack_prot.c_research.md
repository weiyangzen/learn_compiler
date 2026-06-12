# Research: sources/valgrind/none/tests/solaris/stack_prot.c

## Purpose
Validates that Solaris `/proc/self/xmap` reports the current stack mapping with read/write but not execute permissions under Valgrind.

## Important APIs/Data Structures
`prxmap_t`, `fopen`, `fread`, `fclose`, `uintptr_t`, and mapping flags `MA_READ`, `MA_WRITE`, `MA_EXEC` are central.

## Control Flow
The test captures a local variable address, reads chunks of xmap entries, finds the mapping containing that address, checks its flags, and fails if the stack is missing or executable.

## Dependencies
Depends on Solaris procfs xmap and `<procfs.h>`.

## Integration Points
Integrates with Valgrind procfs mapping simulation and stack permission policy.

## Risks
A fixed 32-entry buffer is read repeatedly, but partial final reads are handled. Nonstandard executable-stack configurations would fail the protection check.

## Test/Build Signals
Exit 0 indicates the stack was found and has exactly read/write permissions among the checked bits.
