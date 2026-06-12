# Research: sources/valgrind/memcheck/tests/wrap7so.c

## Purpose

`wrap7so.c` provides the shared-library implementation used by `wrap7.c`. Its role is to supply an `actual()` symbol in a sonamed shared object for Valgrind wrapping tests.

## Important APIs/Data Structures

The file defines one function, `actual()`, which prints `in actual-so`. It includes standard I/O and `unistd.h`.

## Control Flow

There is no complex control flow. When `wrap7.c` calls `actual()`, this function prints its message and returns.

## Dependencies

It depends on libc I/O and the build system producing a shared object with the expected soname `wrap7so.so`.

## Integration Points

It is the target library for `wrap7.c`'s `I_WRAP_SONAME_FNNAME_ZU(wrap7soZdso,actual)` wrapper. The test validates Valgrind symbol redirection across executable/shared-object boundaries.

## Risks

If built without the expected soname, the wrapper in `wrap7.c` will not intercept the call. The source itself is simple; integration risk is mainly in shared-library build/link metadata.

## Test/Build Signals

Build success should produce a loadable shared object. Runtime success in the paired test includes this file's `in actual-so` message inside wrapper pre/post output.
