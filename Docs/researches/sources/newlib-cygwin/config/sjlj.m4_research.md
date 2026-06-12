# Research: sources/newlib-cygwin/config/sjlj.m4

## Purpose

`sjlj.m4` detects whether the compiler is configured to use setjmp/longjmp exception handling. This informs runtime libraries that need to adjust exception-related behavior for SJLJ targets.

## Important APIs and Data Structures

- `GCC_CHECK_SJLJ_EXCEPTIONS` is the only macro.
- `ac_cv_sjlj_exceptions` caches `yes` or `no`.
- The test relies on the compiler-defined `__USING_SJLJ_EXCEPTIONS__` macro.

## Control Flow

The macro compiles a program that deliberately becomes invalid if `__USING_SJLJ_EXCEPTIONS__` is defined. A successful compile means SJLJ exceptions are not in use; a failed compile means they are.

## Dependencies

It depends on `AC_COMPILE_IFELSE`, the active compiler, and the compiler predefining `__USING_SJLJ_EXCEPTIONS__` when appropriate.

## Integration Points

GCC runtime configuration can use the cached result to select exception implementation paths or Makefile conditionals, although this macro itself does not emit a define.

## Risks

The probe assumes the compiler uses this exact preprocessor macro. A compiler with SJLJ exceptions but no macro will be reported as `no`. Since no `AC_DEFINE` is emitted, callers must consume the cache variable directly.

## Test and Build Signals

Configure should report whether SJLJ exceptions are configured. Builds for known SJLJ targets should produce `ac_cv_sjlj_exceptions=yes`; DWARF/zero-cost exception targets should report `no`.
