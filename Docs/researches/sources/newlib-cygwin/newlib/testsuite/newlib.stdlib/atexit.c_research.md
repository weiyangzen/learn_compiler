# Research: sources/newlib-cygwin/newlib/testsuite/newlib.stdlib/atexit.c

## Purpose
This test validates `atexit` and `on_exit` registration plus process-exit callback ordering. It is primarily an output-order test: normal exit should print callbacks in reverse registration order.

## Important APIs/Data Structures
The file defines callback functions `a`, `b`, `c`, and `newline`. `a` and `b` print single letters, `c(int, void *)` prints the exit status and the first byte of its argument, and `newline` terminates the line. The key APIs are `atexit`, `on_exit`, `printf`, `abort`, and `exit`.

## Control Flow
`main` registers `newline`, `a`, `b`, `c` with argument `"c"`, and `a`, then calls `exit(0)`. Exit processing should run the most recently registered callback first, producing `a0cba` followed by a newline if `on_exit` receives status 0 and the callbacks run in LIFO order.

## Dependencies
It depends on `<stdlib.h>` and `<stdio.h>`. Correct behavior requires ISO C `atexit` and the `on_exit` extension.

## Integration Points
The test belongs to `newlib.stdlib` and checks a core process-lifecycle contract used by many programs and libraries. The harness likely compares stdout as well as exit status.

## Risks
There are no inline assertions after registration succeeds, so incorrect callback order is only visible through stdout comparison. The exact capacity of the `atexit` table is not tested here, only basic registration and ordering semantics.

## Test/Build Signals
Success exits 0 and emits the expected callback sequence. A registration failure calls `abort`; an ordering mismatch requires expected-output checking to detect.
