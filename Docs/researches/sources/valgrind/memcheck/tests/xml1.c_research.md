# Research: sources/valgrind/memcheck/tests/xml1.c

## Purpose
This C test generates a representative set of Memcheck errors for XML-output testing, with nested stack frames to exercise stack trace reporting.

## Important APIs and Data Structures
The key functions are `frame1`, `frame2`, `frame3`, `main`, and helper `return_arg`. `frame3` allocates an integer array and intentionally performs invalid reads, undefined branches, undefined-address indexing, double free, invalid free, leak creation, and undefined return.

## Control Flow
`main` calls `frame1`, which calls `frame2`, which calls `frame3`. `frame3` emits several memory errors and returns an undefined-derived value; `main` returns a value derived from it. On Solaris, `fcloseall` reduces unrelated libc leak noise.

## Dependencies
It depends on libc `malloc`, `free`, `printf`, and Valgrind platform macro `VGO_solaris` for the optional cleanup path.

## Integration Points
The test is used to validate Memcheck XML diagnostics, including nested stack traces and error kinds. `return_arg` exists to suppress compiler warnings about freeing a stack address.

## Risks
The exact number and classification of errors can vary with compiler optimization and platform libc behavior. The test intentionally leaks and corrupts memory ownership.

## Test/Build Signals
Passing behavior is expected XML/error output from Memcheck, not clean execution. Stack traces should include the `frame1`/`frame2`/`frame3` chain.
