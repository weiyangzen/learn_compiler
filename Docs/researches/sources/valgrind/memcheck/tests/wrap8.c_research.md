# Research: sources/valgrind/memcheck/tests/wrap8.c

## Purpose

`wrap8.c` is a deep-recursion wrapper redirection-stack test. It is similar to `wrap5.c` but uses recursion depth 15 to check that ppc64-linux detects redirection stack overflow while other platforms complete.

## Important APIs/Data Structures

The file uses `Lard` allocation nodes, `fact1()`, `fact2()`, `mul()`, wrappers for both factorial functions, and helper output functions `send()`, `pre()`, and `post()`. Wrappers use `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_W_W()`.

## Control Flow

`main()` computes `fact1(15)`. Recursive functions and wrappers allocate lard nodes, wrappers log through low-level `write()` helpers, and `fact1` wrapper calls `fact2(2)` for `n >= 3`. On non-ppc64 platforms it frees allocations and exits; on ppc64 Valgrind may abort after detecting redirection stack overflow.

## Dependencies

It depends on `valgrind.h`, libc allocation, stdio formatting, `write()`, and platform-specific Valgrind redirection-stack behavior.

## Integration Points

This is part of the wrapper regression family and specifically targets per-thread redirection stack capacity. The comments describe two valid expected outcomes depending on platform.

## Risks

Expected output and exit behavior are platform-dependent. `pre()` and `post()` avoid `printf()` during wrapper calls because intercepted libc internals can alter call stacks on ppc64.

## Test/Build Signals

On ppc64-linux, expected success is a detected stack overflow and Valgrind abort. Elsewhere, expected success is normal completion with deterministic wrapper trace and allocation cleanup.
