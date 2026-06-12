# Research: sources/valgrind/memcheck/tests/wrap4.c

## Purpose

`wrap4.c` tests that a wrapper can safely call another wrapped function while executing. It intentionally changes the factorial result when run under Valgrind to prove nested wrapped calls occur.

## Important APIs/Data Structures

The important APIs are wrappers for `fact1()` and `fact2()`, `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_W_W()`. `mul()` prevents loop conversion.

## Control Flow

`main()` computes `fact1(5)`. The `fact1` wrapper calls the original, prints the result, and for `n >= 3` additionally calls `fact2(2)`, which itself routes through its wrapper. This extra call changes the Valgrind result from native factorial behavior.

## Dependencies

It depends on `valgrind.h` and standard I/O. Static function declarations keep the wrapped functions local to the executable.

## Integration Points

This test targets nested redirection behavior in Valgrind's wrapping support, building on `wrap3.c` by adding wrapper-initiated wrapped calls.

## Risks

The expected result differs between native and Valgrind execution, so expected files must match the execution mode. Reentrant wrapping bugs may appear as wrong results or stack corruption.

## Test/Build Signals

Under Valgrind, expected output includes nested wrapper traces and final `fact1(5) = 162`. Native execution should produce the ordinary factorial result.
