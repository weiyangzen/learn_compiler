# Research: sources/valgrind/none/tests/s390x/spechelper-algr.c

## Purpose
`spechelper-algr.c` verifies branch-mask behavior after 64-bit add-logical-register (`ALGR`) sets each possible condition code.

## Important APIs/Data Structures
The `branch(mask,_v1,_v2)` macro executes `algr`, branches with `brc <mask>`, and returns whether the branch was taken. Test functions `algr_cc_0` through `algr_cc_3` encode expected truth tables.

## Control Flow
Each test function chooses operands that produce one condition-code case, tries branch masks 0 through 15, counts expected versus unexpected outcomes, and prints `OK` or `FAILED`. `main` runs all four cases.

## Dependencies
It uses standard I/O and s390x inline assembly with `algr`, `brc`, `mvi`, and `bcr`.

## Integration Points
This special-helper test checks Valgrind's condition-code computation and branch helper logic for unsigned 64-bit addition.

## Risks
Operand choices must reliably produce the intended condition code. The cc=2 test intentionally relaxes the `ok == 16` check in the source, so preserving the existing assertion logic matters.

## Test/Build Signals
Successful execution prints four `OK` lines. Any branch truth-table mismatch prints `FAILED`.
