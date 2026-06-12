# Research: sources/valgrind/none/tests/s390x/spechelper-icm-1.c

## Purpose
`spechelper-icm-1.c` verifies branch-mask truth tables after `ICM` sets condition codes for different masks and loaded byte patterns.

## Important APIs/Data Structures
The `branch(mask,icmm,_v1)` macro loads a zero word, executes `icm` with a selected mask and memory value, then tests `brc <mask>`. Test functions cover mask zero, zero value, and one- through four-byte loads with most-significant bit set or not set.

## Control Flow
Each test function runs all branch masks for a condition-code scenario, counts correct/incorrect decisions, and prints `OK` or `FAILED`. `main` runs all ICM scenarios in sequence.

## Dependencies
It uses standard I/O and s390x inline assembly with fixed registers 0 and 1.

## Integration Points
This special-helper test focuses on condition-code generation for `ICM` and subsequent conditional branch interpretation, separate from the data-layout test in `icm.c`.

## Risks
The source is highly repetitive and easy to break with copy/paste changes. Condition-code expectations depend on both selected mask bytes and the sign bit of the assembled loaded field.

## Test/Build Signals
Successful execution prints `OK` for every ICM condition-code scenario. Any truth-table mismatch prints `FAILED`.
