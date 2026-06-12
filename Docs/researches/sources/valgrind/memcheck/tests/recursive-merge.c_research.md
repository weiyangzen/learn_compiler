# Research: sources/valgrind/memcheck/tests/recursive-merge.c

## Purpose

`recursive-merge.c` exercises Valgrind stack backtrace printing and the runtime monitor option `merge-recursive-frames`. It generates configurable recursive call sequences and prints backtraces under several merge depths.

## Important APIs and Data Structures

The main data structure is `void (*fnptr[256])(char *, char *)`, mapping characters to functions `f_a`, `f_b`, `f_c`, `f_d`, and terminator `stacktrace`. Macros and client requests include `BODY`, `VALGRIND_PRINTF_BACKTRACE`, and `VALGRIND_MONITOR_COMMAND`.

## Control Flow

`main` initializes the function table, calls `doit` with the original monitor setting, then sets `merge-recursive-frames` to 3, 2, 1, and 0 and calls `doit` after each change. `doit` walks command-line strings through the function table until a null byte dispatches to `stacktrace`.

## Dependencies

It depends on `stdlib`, `stdio`, and `valgrind.h`. The noinline attributes preserve visible frames for meaningful backtraces.

## Integration Points

The file integrates with Valgrind core monitor commands and backtrace formatting, not just Memcheck. It is useful for expected-output tests of recursive-frame compression.

## Risks

Compiler inlining or tail-call optimization would erase frames, so the noinline attributes and function-pointer dispatch are important. Expected output is sensitive to backtrace formatting changes.

## Test and Build Signals

Signals are stderr/stdout backtraces showing different recursive-frame merge behavior after each monitor command, with stable frame names `f_a` through `f_d`.
