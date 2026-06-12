# Research: sources/valgrind/memcheck/tests/wrap7.c

## Purpose

`wrap7.c` tests wrapping a function that lives in a separate shared object. It verifies soname-qualified wrapping for `actual()` from `wrap7so.so`.

## Important APIs/Data Structures

The wrapper uses `I_WRAP_SONAME_FNNAME_ZU(wrap7soZdso,actual)`, `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_v_v()`. `actual()` is declared `extern`.

## Control Flow

`main()` prints `starting` and calls the shared-library `actual()`. Under Valgrind, the soname-qualified wrapper prints pre/post messages around the original shared-object function.

## Dependencies

It depends on `valgrind.h`, standard I/O, dynamic linking against the companion shared object, and Valgrind's `Zd` name encoding for a dot in the soname.

## Integration Points

This file pairs directly with `wrap7so.c`. It targets wrapper behavior for shared objects, including platforms such as ppc64-linux where shared-object wrapping has extra complications.

## Risks

The wrapper will not match if the shared object's soname or encoded name changes. Link/run paths must make `wrap7so.so` available.

## Test/Build Signals

Success under Valgrind shows `wrapper-pre`, `in actual-so`, and `wrapper-post`. Native execution only prints the shared object's original message.
