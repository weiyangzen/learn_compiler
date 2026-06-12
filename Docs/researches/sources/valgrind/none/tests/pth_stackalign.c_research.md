# Research: sources/valgrind/none/tests/pth_stackalign.c

## Purpose
This test checks stack alignment for newly created pthreads by printing the low two bits of the address of a local argument slot.

## Important APIs/data structures
`thread_main()` casts `&arg` to `uintptr_t` and prints `address & 3U` using `PRIuPTR`. `main()` uses a single `pthread_t`.

## Control flow
`main()` creates one worker thread and joins it, reporting detailed errors via `strerror` if either pthread call fails. The worker prints the observed alignment and returns.

## Dependencies
The source depends on POSIX threads, integer-format macros from `<inttypes.h>`, and standard diagnostics.

## Integration points
It probes Valgrind's thread stack allocation/alignment behavior and ABI compliance for pthread entry frames.

## Risks
The printed value is ABI- and architecture-sensitive, so expected-output files must match the target. The test observes stack alignment indirectly via a local variable address.

## Test/build signals
A normal run prints `alignment = N` and exits `0`. Nonzero alignment where zero is expected, or pthread create/join errors, indicate stack setup problems.
