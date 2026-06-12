# Research: sources/valgrind/none/tests/s390x/spechelper-or.c

## Purpose
Verifies CC production for the s390x `or` register instruction followed by conditional branch. It tests zero and all-ones results to distinguish zero-result CC from nonzero/sign-related CC.

## Important APIs/Data Structures
The `branch(mask, _v1, _v2)` macro emits `or`, then `brc`, and stores branch-taken state. `or_1` tests `0 | 0`; `or_2` tests `0 | ~0`.

## Control Flow
`main()` runs both scenarios. Each scenario executes the instruction under all 16 branch masks and compares the taken/not-taken outcome to the expected CC mask set.

## Dependencies
Depends on `<stdio.h>` and inline s390x assembly. It uses register constraints for operands and a `Q` memory output for the branch-taken byte.

## Integration Points
Feeds the s390x spechelper regression set by stressing `or` as a CC-setting logical instruction that Valgrind may combine with a following branch.

## Risks
The expected CC matrix is embedded manually and only covers two operand classes. The file is not portable and requires assembler support for s390x `or` and branch syntax.

## Test/Build Signals
Passing output is two `OK` lines. A mismatch indicates incorrect logical-result CC modeling, especially zero versus nonzero/MSB handling.
