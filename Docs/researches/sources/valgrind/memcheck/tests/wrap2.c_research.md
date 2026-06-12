# Research: sources/valgrind/memcheck/tests/wrap2.c

## Purpose

`wrap2.c` tests Valgrind wrapping of a recursive function. It ensures recursive calls to `fact()` route through the wrapper while the wrapper can call the original function safely.

## Important APIs/Data Structures

Key APIs are `I_WRAP_SONAME_FNNAME_ZU(NONE,fact)`, `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_W_W()`. `mul()` is marked `noinline` to prevent the factorial from becoming a compiler-optimized loop.

## Control Flow

`main()` calls `fact(5)`. Each recursive `fact()` call enters the wrapper, prints a pre message, calls the original factorial body, prints the result, and returns it.

## Dependencies

The file depends on Valgrind wrapper macros and standard I/O. It relies on compiler behavior constrained by `noinline`.

## Integration Points

It expands the wrapper test suite from simple calls to recursive reentry. The result and trace are compared by the surrounding Memcheck tests.

## Risks

Aggressive optimization could still change recursion shape if attributes are ignored. Wrapper reentry must maintain correct original-function identity for nested calls.

## Test/Build Signals

Success is the expected nested wrapper trace and final `fact(5) = 120` under Valgrind, with no crashes in recursive `CALL_FN_W_W()`.
