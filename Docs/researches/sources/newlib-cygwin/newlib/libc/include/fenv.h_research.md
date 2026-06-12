# Research: sources/newlib-cygwin/newlib/libc/include/fenv.h

## Purpose
This header declares the C floating-point environment API for exceptions, rounding modes, and environment save/restore operations.

## Important APIs/data structures
It includes `sys/fenv.h` for `fenv_t`, `fexcept_t`, and target constants. It declares `feclearexcept`, `fegetexceptflag`, `feraiseexcept`, `fesetexceptflag`, `fetestexcept`, `fegetround`, `fesetround`, `fegetenv`, `feholdexcept`, `fesetenv`, and `feupdateenv`.

## Control flow
There is no header runtime flow. Callers invoke implementation functions to inspect and modify hardware or software floating-point state.

## Dependencies
It depends on `sys/fenv.h` and C++ linkage guards.

## Integration points
Libm and application code use this API for standards-compliant floating-point exception and rounding control. Target-specific implementation supplies the behavior.

## Risks
Floating-point environment support varies by architecture. If `sys/fenv.h` definitions do not match hardware capabilities, functions may be stubs or incomplete.

## Test/build signals
Tests should check exception raising/testing, rounding-mode changes, and environment save/restore on targets with real FP support.
