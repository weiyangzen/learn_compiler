# Research: sources/valgrind/massif/tests/basic.c

## Purpose
This fixture creates a simple up-then-down heap profile to validate Massif's graph and snapshot output for ordinary malloc/free activity.

## Important APIs and Data Structures
- Uses `malloc` and `free`.
- Stores `N` allocation pointers in a local `int* a[N]` array.

## Control Flow
- `main` allocates 36 blocks of 400 bytes.
- It frees the first 35 blocks, leaving one block live at exit.
- The comments note that 36 iterations produce enough snapshots to fill the text graph.

## Dependencies
- Depends on libc allocation only.
- Harness options and expected output are declared in the Massif test makefile.

## Integration Points
- Validates Massif snapshot timing, peak selection, deallocation accounting, and output rendering through `ms_print`.

## Risks
- Changing `N` or allocation size changes graph shape and expected snapshot count.
- Compiler behavior is not a major risk because allocation calls are direct from `main`.

## Test/Build Signals
- Passing output shows a rising total, a peak, then falling totals with 400-byte useful heap increments and no slop from the chosen size.
