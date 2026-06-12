# Research: sources/valgrind/none/tests/s390x/spechelper-ltr.c

## Purpose
Checks special-helper handling for `ltr` by loading/testing a register and immediately branching on every branch mask. It covers the three architecturally important outcomes: zero, positive, and negative input.

## Important APIs/Data Structures
The `branch(mask, _v1)` macro executes `ltr %[b1],%[b1]`, branches with `brc`, and reports whether the branch was taken. Test functions `ltr_1`, `ltr_2`, and `ltr_3` encode expected outcomes for value `0`, `42`, and `-100`.

## Control Flow
`main()` invokes the three scenario functions. Each scenario evaluates masks 0..15 against the expected condition-code class and prints `OK` only if all decisions match.

## Dependencies
Uses `<stdio.h>`, GNU statement expressions, and s390x inline assembly with `ltr`, `brc`, `mvi`, and `bcr`. No local helper header is used.

## Integration Points
Integrates with the s390x none-test suite as a focused CC-and-branch regression for Valgrind's lifted `ltr` semantics and branch folding/spechelper logic.

## Risks
The test assumes 32-bit signed interpretation of the `unsigned` temporary after assignment from a negative `int`; compiler and assembler behavior must match s390x register semantics. It also depends on branch-mask constants remaining hand-aligned with CC values.

## Test/Build Signals
A successful run prints three `OK` lines. Any `FAILED` line narrows the bug to the `ltr` CC result or to `brc` mask evaluation after Valgrind translation.
