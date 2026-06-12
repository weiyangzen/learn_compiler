# Research: sources/valgrind/memcheck/tests/wrap3.c

## Purpose

`wrap3.c` tests function wrapping for mutually recursive functions. It verifies that separate wrappers for `fact1()` and `fact2()` can coexist and call their respective originals through alternating recursion.

## Important APIs/Data Structures

The file defines wrappers with `I_WRAP_SONAME_FNNAME_ZU(NONE,fact1)` and `I_WRAP_SONAME_FNNAME_ZU(NONE,fact2)`. Both use `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_W_W()`.

## Control Flow

`main()` calls `fact1(5)`. `fact1()` and `fact2()` alternate until the base case. Under Valgrind, every call is wrapped, prints pre/post lines, delegates to the original, and returns the computed factorial.

## Dependencies

It depends on `valgrind.h`, standard I/O, and `noinline` annotations to preserve callable functions.

## Integration Points

The test checks Valgrind's redirection stack with two wrapped symbols in the same executable and complements the single-recursion case in `wrap2.c`.

## Risks

The two wrappers must not confuse original-function handles. Optimizer changes to mutual recursion could reduce wrapper coverage.

## Test/Build Signals

Success is an interleaved wrapper trace for both functions and a final `fact1(5) = 120` under Valgrind.
