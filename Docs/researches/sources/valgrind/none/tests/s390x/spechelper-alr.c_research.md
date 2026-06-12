# Research: sources/valgrind/none/tests/s390x/spechelper-alr.c

## Purpose
`spechelper-alr.c` verifies branch-mask behavior after 32-bit add-logical-register (`ALR`) sets each possible condition code.

## Important APIs/Data Structures
The `branch(mask,_v1,_v2)` macro executes `alr`, tests `brc <mask>`, and returns a byte indicating branch taken. Functions `alr_cc_0` through `alr_cc_3` define expected outcomes.

## Control Flow
Each condition-code function selects operands, runs all 16 branch masks, tracks wrong and ok counts, and prints `OK` or `FAILED`. `main` runs the four condition-code cases.

## Dependencies
It depends on standard I/O and s390x inline assembly.

## Integration Points
This file targets Valgrind special-helper correctness for 32-bit unsigned logical addition and branch condition interpretation.

## Risks
The branch mask truth table is hand-coded and repetitive, so accidental edits can invert expected mask behavior. Fixed unsigned operand widths distinguish it from `spechelper-algr.c`.

## Test/Build Signals
Successful execution prints four condition-code test headers followed by `OK`.
