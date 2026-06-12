# Research: sources/valgrind/none/tests/s390x/ex.c

## Purpose
`ex.c` tests the s390x `EX` instruction, including length modification, zero-register behavior, system-call target modification, and executing PC-relative or branch-and-link targets.

## Important APIs/Data Structures
The test uses global `buffer` and `target` strings plus inline assembly blocks. There are no reusable APIs; `main` is the test body.

## Control Flow
`main` disables stdout buffering, copies data using `EX` over an `mvc` template, writes target text through an `EX`-targeted `svc`, modifies an `svc 0` into a write syscall, then computes offsets after `EX` targets PC-relative and branch-link instructions.

## Dependencies
It depends on s390x assembler mnemonics `larl`, `lghi`, `ex`, `mvc`, `svc`, `sgrk`, and `brasl`, and standard `stdio.h`.

## Integration Points
This is a focused Valgrind none-tool regression test for execute-instruction translation. It stresses VEX handling of dynamically modified target instructions.

## Risks
The syscall-number case assumes Linux s390x calling convention and `svc 4`/write behavior. Inline assembly clobbers fixed registers and memory, so changes must preserve register setup exactly.

## Test/Build Signals
Expected output includes before/after buffer states, target writes, and fixed offset values. Build requires s390x assembler support.
