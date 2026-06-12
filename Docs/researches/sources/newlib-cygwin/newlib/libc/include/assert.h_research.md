# Research: sources/newlib-cygwin/newlib/libc/include/assert.h

## Purpose
This header implements the standard `assert` macro and declares assertion failure handlers. It disables assertions under `NDEBUG` and reports file, line, function, and expression otherwise.

## Important APIs/data structures
It defines `assert(e)`, selects `__ASSERT_FUNC` from `__PRETTY_FUNCTION__`, `__func__`, `__FUNCTION__`, or null, and declares noreturn `__assert` and `__assert_func`. For C11 non-C++ mode it maps `static_assert` to `_Static_assert`.

## Control flow
In active builds, `assert(e)` evaluates the expression and calls `__assert_func` when false. Under `NDEBUG`, it compiles to `((void)0)` and does not evaluate the expression.

## Dependencies
It includes `_ansi.h` for `_ATTRIBUTE` and wraps declarations for C++ linkage.

## Integration points
All C/C++ code using newlib assertions depends on this header and the libc implementation of `__assert_func`.

## Risks
Assertions must not contain required side effects because `NDEBUG` removes evaluation. Function-name detection varies by compiler and language standard.

## Test/build signals
Compile tests should cover C89, C99, C11, and C++ modes. Runtime tests should verify assertion failure output and noreturn behavior in debug builds.
