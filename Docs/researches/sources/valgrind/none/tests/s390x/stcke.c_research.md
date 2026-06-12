# Research: sources/valgrind/none/tests/s390x/stcke.c

## Purpose
Tests extended clock storage via `stcke`, including extraction of the packed time field from a two-word result. Like the `stck` test, it checks that elapsed virtual clock time roughly matches a one-second sleep.

## Important APIs/Data Structures
`union stcke` overlays two unsigned-long words with a packed reader struct containing padding, a 64-bit time field, extra time bits, and a program field. `stcke()` emits the instruction and returns CC; `clockticks_in_msec()` converts tick deltas.

## Control Flow
`main()` stores start and end extended-clock records around `sleep(1)`, extracts `reader.time`, converts the delta, and prints pass/fail for the accepted timing window.

## Dependencies
Uses `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, packed struct layout, and s390x inline assembly. No local project headers are included.

## Integration Points
Covers Valgrind's extended clock instruction support and packed memory layout semantics for s390x clock facilities.

## Risks
The packed overlay is layout-sensitive and endian-sensitive. Timing tolerance may be flaky on slow hosts, and incorrect CC handling only prints a warning rather than failing via exit status.

## Test/Build Signals
Passing output is `OK.....Testcase passed` with no CC warning. Build success confirms assembler support for `stcke`; output mismatches indicate clock value formatting or virtual time issues.
