# Research: sources/valgrind/none/tests/x86/getseg.c

## Purpose
This small test verifies reading the `gs` segment selector into different operand sizes. It checks that `movl %gs, reg` and `movw %gs, reg` produce equivalent low selector values.

## Important APIs/Data Structures
`main` declares `unsigned short gsw` and `unsigned long gsl` as the two result slots. There are no helper functions or exported APIs.

## Control Flow
`main` initializes each output register operand to all ones inside inline assembly, moves `%gs` into it using long and word forms, compares `gsl == gsw`, prints `PASS` or `FAIL`, and exits.

## Dependencies
The file depends on `<stdio.h>` and GCC x86 inline assembly. It relies on segment-register move instructions and on the compiler accepting `%gs` as an assembly operand source.

## Integration Points
This source tests Valgrind's x86 segment-register read semantics and operand-size handling. It is a standalone executable whose result is a single PASS/FAIL line.

## Risks
Segment selector behavior can differ across OS and execution mode. The test compares only the numerical selector value, not the hidden segment base or limit. It is not meaningful outside x86.

## Test/Build Signals
The expected stdout is `PASS`. `FAIL` means the long and word segment moves are modeled inconsistently, likely due to upper-bit handling in the long destination.
