# Research: sources/valgrind/memcheck/tests/linux/stack_changes.c

## Purpose
Verifies that Valgrind notices user-level stack changes made through libc `ucontext` APIs.

## Important APIs/data structures
Uses `ucontext_t`, `getcontext`, `makecontext`, `swapcontext`, `setcontext`, anonymous `mmap`, and `VALGRIND_STACK_REGISTER`/`VALGRIND_STACK_DEREGISTER`.

## Control flow
Two alternate stacks are allocated and registered. Two contexts call `hello`, bouncing control between each other with `setcontext` until the counter reaches the stop condition, then returning to the saved original context.

## Dependencies
Depends on working `ucontext` support and `tests/sys_mman.h` for mmap constants. Uses Valgrind stack-registration client requests from `valgrind.h`.

## Integration points
Connects libc context switching with Valgrind's stack tracking so Memcheck does not report false positives on alternate stacks.

## Risks
`ucontext` support is deprecated or incomplete on some platforms. The mapped stacks are not unmapped, so the test focuses on stack tracking rather than resource cleanup.

## Test/build signals
Expected runtime output is three `hello, world` lines. Memcheck should track stack changes cleanly after explicit stack registration.
