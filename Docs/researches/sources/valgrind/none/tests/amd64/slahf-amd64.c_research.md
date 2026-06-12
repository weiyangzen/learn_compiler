# Research: sources/valgrind/none/tests/amd64/slahf-amd64.c

## Purpose
This test validates amd64 `lahf` and `sahf` behavior: loading selected flags into AH and restoring selected flags from AH.

## Important APIs/Data Structures
Assembly helpers `lahf_0()` and `lahf_1()` set flags through subtraction and then execute `lahf` via raw opcode `0x9F`. `sahf_then_lahf(ULong)` moves the argument into `rax`, executes `sahf` via opcode `0x9E`, clears `rax`, then executes `lahf` to observe which flag bits persisted.

## Control Flow
`main()` prints the two direct `lahf` cases, then iterates byte values 0 through 254, shifts each into AH position, calls `sahf_then_lahf()`, and prints the input-to-output mapping.

## Dependencies
The file depends on `<stdio.h>`, amd64 top-level assembly, and raw opcode emission for `lahf`/`sahf`.

## Integration Points
The amd64 makefile distributes `slahf-amd64.stdout.exp` and `.vgtest`, and includes `slahf-amd64` in conditional check programs alongside `shrld`.

## Risks
Only LAHF/SAHF-visible flags are observable; other flag state is intentionally ignored. The test relies on AH semantics in 64-bit mode and on deterministic arithmetic flag setup before `lahf`.

## Test/Build Signals
The expected output is a stable mapping of input AH values to observed LAHF results. Any mismatch points to incorrect flag packing or unpacking.
