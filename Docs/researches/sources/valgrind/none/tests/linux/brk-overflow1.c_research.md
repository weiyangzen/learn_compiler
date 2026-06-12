# Research: sources/valgrind/none/tests/linux/brk-overflow1.c

## Purpose
This file is a small regression test for heap `brk`/`sbrk` growth accounting. It requests more than the stated default 8 MB brk segment in one call, checking that the runtime or Valgrind wrapper handles an oversized single heap extension request without corrupting state.

## Important APIs/data structures
The only external API is `sbrk()` from `<unistd.h>`. The global `volatile void *ptr` stores the return value so the compiler cannot optimize the call away even though the program does not use the memory.

## Control flow
`main()` calls `sbrk(9*1024*1024)` once and returns 0. There is no explicit error handling; the test relies on the harness observing whether the call is accepted, rejected cleanly, or causes Valgrind/runtime failure.

## Dependencies
The dependency surface is intentionally minimal: libc's `sbrk()` and a Unix-like process model with a brk heap. The test assumes the Valgrind environment has a default brk segment size relevant to the 8 MB comment.

## Integration points
This test integrates with memory segment tracking in Valgrind's core. It probes the boundary between client heap growth requests and Valgrind's reserved/managed brk segment.

## Risks
The program does not inspect `sbrk()`'s return value, so it is not a standalone semantic assertion. Its value is detecting crashes, warnings, or harness-observed diagnostics rather than functional output.

## Test/build signals
A build should only need a C compiler and `<unistd.h>`. Runtime should complete quickly; any unexpected Valgrind assertion, address-space accounting failure, or abnormal termination is the significant failure signal.
