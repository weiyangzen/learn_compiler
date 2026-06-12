# Research: sources/valgrind/none/tests/s390x/crj.c

## Purpose
This file tests the s390x `CRJ` compare-and-relative-branch instruction for signed 32-bit register operands under all branch masks: never, always, equality, inequality, greater-than, less-than, and inclusive comparisons.

## Important APIs/Data Structures
Each `compare_*` function pins `value1` and `value2` into registers 7 and 8, emits `CRJ(7,8,8,mask)` from `opcodes.h`, and branches to small printing functions such as `if_eq`, `if_gt`, or `if_not_taken`. `BRASLCLOBBER` describes the call-clobbered general and floating-point registers touched by inline `brasl` calls.

## Control Flow
`main()` calls every comparison function with `-12`, `42`, and `100` compared against `42`. Inside each function, inline assembly reserves stack space, executes `CRJ`, calls the not-taken handler if control falls through, jumps over the taken handler, or branches to the taken handler when `CRJ` succeeds.

## Dependencies
The file depends on `<stdio.h>`, `<stdint.h>`, and `opcodes.h`. It requires s390x assembly, stack-pointer register 15 conventions, and callable C labels/functions for `brasl`.

## Integration Points
It integrates with the s390x Valgrind instruction tests by validating both comparison semantics and relative-branch target handling in translated code.

## Risks
Manual stack adjustment and broad clobber declarations are essential; mistakes can break C call ABI assumptions. The test checks printed control flow, so function text and call ordering are part of the expected signal.

## Test/Build Signals
Successful execution prints the expected relation strings for each input triple, plus consistent `taken`/`not taken` results for the never and always masks.
