# Research: sources/newlib-cygwin/config/math.m4

## Purpose

`math.m4` provides small GCC configure helpers for detecting libm, math headers, and individual math functions. It supports portable feature defines for runtime libraries using system math APIs.

## Important APIs and Data Structures

- `GCC_CHECK_LIBM` checks for `sin` in `-lm`.
- `GCC_CHECK_MATH_HEADERS` checks `math.h` and `complex.h`.
- `GCC_CHECK_MATH_FUNC([name])` checks a named math function and defines `HAVE_name`.
- Cache variables follow `gcc_cv_math_func_<name>`.

## Control Flow

The function-specific macro requires the libm and header checks, then compiles and links a program including `complex.h` before `math.h` when available. It assigns the requested function to a generic function pointer so macros or declarations are exercised. Success defines the uppercase `HAVE_<name>` form.

## Dependencies

The file depends on Autoconf library/header checks, the C compiler and linker, `math.h`, `complex.h`, and libm where required.

## Integration Points

Runtime libraries can call `GCC_CHECK_MATH_FUNC` for each optional math routine and use generated config defines to compile fallback implementations.

## Risks

The pointer-cast probe verifies link availability but not function semantics. Some systems expose math functions as macros, which is why headers are included, but unusual prototypes may still evade or break the test. Linking depends on prior `-lm` detection.

## Test and Build Signals

Configure should report libm/header checks and each requested math function. Builds should define only functions that can be linked with the chosen math libraries.
