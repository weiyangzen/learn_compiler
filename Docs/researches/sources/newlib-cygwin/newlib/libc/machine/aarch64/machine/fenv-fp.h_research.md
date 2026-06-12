# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/machine/fenv-fp.h

## Purpose
implements inline AArch64 floating-point environment operations over FPCR/FPSR registers.

## Important APIs/Data Structures
Functions observed: `feclearexcept`, `fegetenv`, `fegetexceptflag`, `fegetround`, `feholdexcept`, `feraiseexcept`, `fesetenv`, `fesetexceptflag`, `fesetround`, `fetestexcept`, `feupdateenv`. These operate on `fenv_t` and `fexcept_t` definitions supplied by `sys/fenv.h`.

## Control Flow
Each inline function reads FPCR or FPSR with `mrs`, masks or updates exception/rounding bits, then writes back with `msr`; save/hold/update flows combine environment snapshots with exception state changes.

## Dependencies
This file depends on macros and typedefs from `sys/fenv.h`, especially register access helpers, exception masks, and rounding-mode bit positions.

## Integration Points
It is included by the public AArch64 fenv path to provide the actual inline implementations behind standard `<fenv.h>` APIs.

## Risks
Wrong bit masks or register writes can silently break floating-point exception reporting, rounding mode changes, or environment restore semantics.

## Test/Build Signals
Floating-point environment tests should cover each exception flag, all rounding modes, hold/update behavior, and compilation with inline/static settings.
