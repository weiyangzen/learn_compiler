# Research: sources/newlib-cygwin/newlib/libm/common/math_err.c

## Purpose
`math_err.c` implements double-precision special-case error helpers for newer libm algorithms.

## Important APIs/Data Structures
It defines hidden functions `__math_uflow`, `__math_may_uflow` when enabled, `__math_oflow`, `__math_divzero`, `__math_invalid`, `__math_check_uflow`, and `__math_check_oflow`. Internal helpers are `with_errno` and `xflow`.

## Control Flow
Overflow and underflow helpers multiply barrier-protected values to raise floating-point exceptions, then optionally set `errno` through `with_errno`. Division by zero explicitly divides by zero with the requested sign. Invalid input creates a NaN from `(x - x) / (x - x)` and sets `EDOM` unless the original input was already NaN.

## Dependencies
The file depends on `math_config.h` and optionally `<errno.h>` when `WANT_ERRNO` is true. It uses `opt_barrier_double`, `isnan`, and `isinf`.

## Integration Points
`exp`, `exp2`, `log`, `log2`, `pow`, and other double routines call these helpers for POSIX errno and fenv side effects. Declarations are in `math_config.h`.

## Risks
Changing constants in `xflow` can alter exception behavior. `WANT_ERRNO_UFLOW` controls whether `__math_may_uflow` is emitted, so declarations and callers must be configured consistently. Optimizer barriers are important for preserving side effects.

## Test/Build Signals
Tests should check errno and floating-point exceptions for overflow, underflow, divide-by-zero, and invalid inputs under `_IEEE_LIBM` and POSIX modes. Build signals include no missing hidden `__math_*` symbols.
