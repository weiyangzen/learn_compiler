# Research: sources/valgrind/memcheck/tests/wrap1.c

## Purpose

`wrap1.c` is the simplest Valgrind function-wrapping test. It verifies that a wrapper for a function in an executable without a soname intercepts the call and can invoke the original function.

## Important APIs/Data Structures

The important APIs are `I_WRAP_SONAME_FNNAME_ZU(NONE,actual)`, `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_v_v()`. The original function is `actual()`.

## Control Flow

`main()` prints `starting` and calls `actual()`. Under Valgrind, control enters the wrapper, prints a pre message, calls the original `actual()`, prints a post message, and returns.

## Dependencies

It depends on `valgrind.h` wrapping macros and standard I/O. It assumes executables without sonames are identified as `NONE` by Valgrind.

## Integration Points

This is a baseline for later wrapper tests that add recursion, shared libraries, malloc interposition, and argument-count coverage.

## Risks

Compiler inlining could bypass wrapping, so `actual()` is marked `noinline`. Running natively does not exercise the wrapper path.

## Test/Build Signals

Expected Valgrind output includes wrapper pre/post lines around `in actual`. Native output only calls `actual()`, which distinguishes wrapper activation.
