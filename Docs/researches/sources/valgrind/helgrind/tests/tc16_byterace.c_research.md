# Research: sources/valgrind/helgrind/tests/tc16_byterace.c

## Purpose
This test demonstrates byte-granularity race tracking by mixing non-overlapping and overlapping byte accesses in the same array.

## Important APIs/Data Structures
Global `char bytes[10]` is accessed by parent and child. The child increments even indices; the parent first increments odd indices, then increments indices 1, 4, and 7.

## Control Flow
`main()` starts the child, sleeps, performs non-overlapping odd-byte writes, then performs a second loop that overlaps byte 4 with the child's even-byte writes before joining.

## Dependencies
It depends on pthreads, nanosleep, stdio, and stdlib.

## Integration Points
It verifies Helgrind reports only actual byte overlap rather than treating the entire array or word as raced.

## Risks
Compiler optimizations that widen byte writes would change the observed memory accesses, but the simple `char` increments are intended to remain byte-sized.

## Test/Build Signals
Expected stderr reports a race involving byte index 4 and not the non-overlapping odd-byte loop.
