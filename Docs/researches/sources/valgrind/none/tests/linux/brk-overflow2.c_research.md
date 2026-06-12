# Research: sources/valgrind/none/tests/linux/brk-overflow2.c

## Purpose
This companion to `brk-overflow1.c` tests cumulative brk growth. Instead of one oversized request, it performs ten 1 MB `sbrk()` calls, exceeding the stated 8 MB default brk segment by repeated extensions.

## Important APIs/data structures
The test uses `sbrk()` and a global `volatile void *ptr` that captures each returned break address. The loop variable `i` drives ten sequential requests.

## Control flow
`main()` iterates from 0 through 9 and calls `sbrk(1024*1024)` each time. It does not branch on success or failure and returns 0 after the loop.

## Dependencies
It depends on `<unistd.h>` and Unix brk semantics. It is Linux/Valgrind oriented because the comment references a default brk segment size that belongs to the Valgrind test context.

## Integration points
The test stresses incremental heap segment expansion in Valgrind. It is designed to catch code paths that handle each request locally but fail when the aggregate brk region crosses a reserved segment limit.

## Risks
Because no error code is checked, the source is not a precise allocator conformance test. It detects gross failures such as crashes, bad segment bookkeeping, or unexpected diagnostics when run under the harness.

## Test/build signals
Compilation is trivial for a C environment with `sbrk()`. Runtime should be fast and quiet unless the execution environment reports brk overflow behavior; the important signal is stable handling across repeated calls.
