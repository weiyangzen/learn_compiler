# Research: sources/valgrind/none/tests/s390x/spechelper-cr.c

## Purpose
`spechelper-cr.c` verifies branch-mask behavior after signed 32-bit compare register (`CR`).

## Important APIs/Data Structures
The `branch(mask,_v1,_v2)` macro executes `cr`, applies `brc <mask>`, and returns whether the branch was taken. Functions `cr_1`, `cr_2`, and `cr_3` cover equal, greater-than, and less-than cases.

## Control Flow
Each function selects operands for the target signed comparison relation, tries all branch masks, counts correct and incorrect outcomes, and prints `OK` or `FAILED`. `main` invokes the three cases.

## Dependencies
It depends on standard I/O and s390x inline assembly.

## Integration Points
This complements `spechelper-clr.c` by checking signed compare condition-code mapping in Valgrind special helpers.

## Risks
The file relies on hand-coded branch-mask truth tables. Signedness is central: changing operand types or values can alter the intended condition code.

## Test/Build Signals
Successful execution prints three `OK` lines after the test headers.
