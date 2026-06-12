# Research: sources/valgrind/memcheck/tests/amd64/shr_edx.c

## Purpose
This regression test checks definedness and branch behavior after shifting the 32-bit `%edx` subregister right by 16 when some source bits are undefined.

## Important APIs/Data Structures
Globals `data` and `result` feed a hand-written assembly function `shrl32_with_0x10`. The function saves `%rdx`, loads `data`, executes `shr $0x10, %edx`, branches on nonzero, stores `result`, and restores `%rdx`.

## Control Flow
`main` allocates uninitialized data, overlays selected bytes in `data`, calls the assembly function for a nonzero and zero high-word case, and prints the resulting branch outcome.

## Dependencies
It depends on amd64 assembly, global symbol addressing, and no-PIE linking. Warning suppression covers intentional uninitialized reads.

## Integration Points
Built by `amd64/Makefile.am` outside Darwin. It validates Memcheck/VEX condition-code definedness after 32-bit shifts in a 64-bit register context.

## Risks
The typo in printed text is part of expected output. PIE or compiler changes that affect global access can break the assembly.

## Test/Build Signals
Expected stdout contains two result lines, one for nonzero branch and one for zero branch, without unexpected Memcheck complaints.
