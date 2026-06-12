# Research: sources/valgrind/memcheck/tests/darwin/scalar_vfork.c

## Purpose

`sources/valgrind/memcheck/tests/darwin/scalar_vfork.c` isolates Darwin scalar testing around `vfork`. The source is 13 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include "scalar.h"; functions main; notable calls/client APIs fork, vfork. Source comments identify the intent as: __NR_vfork --> __NR_fork [we can't use vfork()].

## Control Flow

Control flow starts at `main`, creates parent/child process paths and checks behavior across process boundaries, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include "scalar.h"; Darwin-specific libc/syscall behavior.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: process/thread scheduling can affect ordering and output stability.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
