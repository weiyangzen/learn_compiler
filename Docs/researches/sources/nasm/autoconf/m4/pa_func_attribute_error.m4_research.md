# Research: sources/nasm/autoconf/m4/pa_func_attribute_error.m4

## Purpose
Checks whether the compiler supports `__attribute__((error("...")))` without rejecting unreachable calls.

## Important APIs/data structures
Defines `PA_FUNC_ATTRIBUTE_ERROR`, which may define `HAVE_FUNC_ATTRIBUTE_ERROR`.

## Control flow
Compiles a test declaring an error-attributed function and calling it only under `if (0)`. Success means the attribute exists and unreachable calls are tolerated.

## Dependencies
Uses `PA_ATTRIBUTE_SYNTAX`, `AC_COMPILE_IFELSE`, and `AC_DEFINE`.

## Integration points
Included in `PA_COMMON_ATTRIBUTES` so source can use compile-time error helper attributes when supported.

## Risks
A compiler may support the attribute but still diagnose unreachable calls differently under optimization or warning settings.

## Test/build signals
Configure should define `HAVE_FUNC_ATTRIBUTE_ERROR` only when the probe compiles; code using the error attribute should compile in normal builds.
