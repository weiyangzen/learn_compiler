# Research: sources/valgrind/none/tests/s390x/spechelper-slr.c

## Purpose
Tests Valgrind spechelper behavior for unsigned logical subtraction register instruction `slr` and the condition code consumed by a following branch. It covers equal, less-than, and greater-than operand relationships for 32-bit data.

## Important APIs/Data Structures
The `branch(mask, _v1, _v2)` macro executes `slr`, branches with `brc`, and returns whether the branch was taken. The scenario functions `slr_equal`, `slr_less`, and `slr_greater` encode the expected CC mapping: equal yields CC 2, op1 less than op2 yields CC 1, and op1 greater than op2 yields CC 3.

## Control Flow
`main()` calls each scenario. Every scenario checks all 16 branch masks, counts expected and unexpected outcomes, and prints `OK` or `FAILED`.

## Dependencies
Uses `<stdio.h>` and s390x inline assembly only. It relies on GNU C statement expressions, `d` register constraints, `Q` byte stores, and correct `cc` clobber handling.

## Integration Points
Runs as a standalone s390x none test and isolates the `slr`-plus-branch path that Valgrind may lower through special helpers.

## Risks
The test's oracle is hand-written and architecture-specific. Some scenarios intentionally relax the `ok` count check in the less-than case, so regressions are primarily caught by nonzero `wrong` counts.

## Test/Build Signals
Passing output prints `OK` for equal, less, and greater cases. Failures indicate CC comparison ordering or branch-mask interpretation problems after translation.
