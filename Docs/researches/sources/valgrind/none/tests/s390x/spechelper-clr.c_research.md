# Research: sources/valgrind/none/tests/s390x/spechelper-clr.c

## Purpose
`spechelper-clr.c` verifies branch-mask behavior after unsigned 32-bit compare logical register (`CLR`).

## Important APIs/Data Structures
The `branch(mask,_v1,_v2)` macro executes `clr`, branches with `brc`, and returns whether the branch was taken. Test functions `clr_1`, `clr_2`, and `clr_3` cover equal, greater-than, and less-than cases.

## Control Flow
Each test case runs masks 0 through 15, compares taken/not-taken against the expected condition-code truth table, and prints `OK` or `FAILED`. `main` runs all three cases.

## Dependencies
It uses standard I/O and s390x inline assembly instructions `clr`, `brc`, `mvi`, and `bcr`.

## Integration Points
This test checks Valgrind's compare-logical condition-code helper and branch-mask interpretation.

## Risks
Because operands are unsigned, expected ordering differs from signed compare tests when high bits are set. Current chosen operands are simple positive values, so it tests truth-table mapping more than unsigned edge ordering.

## Test/Build Signals
Successful execution prints three `OK` results. Mismatches print `FAILED`.
