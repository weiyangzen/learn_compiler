# Research: sources/valgrind/helgrind/tests/tc08_hbl2.c

## Purpose
This hardware-bus-lock test checks a parent atomically writing a volatile counter while a child reads it until a limit. It validates Helgrind handling of atomic writer versus plain reader patterns.

## Important APIs/Data Structures
Global `volatile int x` is incremented by the parent through architecture-specific `INC` macros. `LIMIT` is 10. The child polls and prints changes.

## Control Flow
`main()` starts a child reader, increments `x` ten times with atomic instructions, sleeps midway to let the child observe progress, joins, and prints the final value. The child polls until `x >= LIMIT`.

## Dependencies
It depends on pthreads, nanosleep, sleep, stdio, platform macro detection, and inline assembly or atomics.

## Integration Points
`Makefile.am` applies the same ARM-specific flag handling as `tc07_hbl1`. The test stresses atomic recognition and expected stdout filtering for scheduling-sensitive progress prints.

## Risks
The source notes output is scheduling-sensitive; expected output must tolerate differing observed intermediate values. Unsupported architectures fail at compile time.

## Test/Build Signals
Expected final output is `done, x = 10`; Helgrind should not report a race caused by the atomic writer pattern.
