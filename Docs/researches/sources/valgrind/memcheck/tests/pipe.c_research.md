# Research: sources/valgrind/memcheck/tests/pipe.c

## Purpose

`pipe.c` is a regression test for Valgrind's syscall wrapper for `pipe`. It checks that 64-bit platforms still treat the argument as an array of two 32-bit `int` file descriptors rather than two 64-bit integers.

## Important APIs and Data Structures

The only significant data structure is `int *filedes = malloc(2 * sizeof(int))`. The syscall-facing API is `pipe(filedes)`.

## Control Flow

`main` allocates the two-int array, calls `pipe`, and exits without closing or freeing. The program is intentionally tiny so any diagnostic is attributable to syscall argument size handling.

## Dependencies

It depends on `stdio`, `unistd`, and `stdlib`. The meaningful behavior depends on Valgrind's platform-specific syscall argument and post-call definedness handling.

## Integration Points

The test integrates with Memcheck's syscall checking and descriptor-output marking for `pipe`. It is especially relevant on 64-bit targets where wrapper code could accidentally use pointer-width slots.

## Risks

Because the program ignores the return value, environmental pipe failure could obscure the intended signal. The leak is incidental and should be filtered or expected by the harness if leak checking is enabled.

## Test and Build Signals

The desired signal is absence of invalid write or undefined-value complaints from the `pipe` wrapper. A regression would look like Memcheck believing the kernel wrote beyond the two `int` slots.
