# Research: sources/newlib-cygwin/winsup/cygwin/math/carg.def.h

Purpose: Provides a type-generic complex argument implementation.

Important APIs/data structures: Defines `__FLT_ABI(carg)(__FLT_TYPE __complex__ z)`, returning `__FLT_ABI(atan2)(__imag__ z, __real__ z)`.

Control flow: Extracts imaginary and real components and delegates quadrant/sign handling to the precision-specific `atan2`.

Dependencies: Requires macro definitions from `complex_internal.h` and a matching `atan2` implementation for the selected floating type.

Integration points: `cargl.c` instantiates this for long-double complex. Other complex polar operations can depend on consistent argument calculation.

Risks: Signed zero, infinities, and NaNs are entirely controlled by `atan2`; regressions there propagate to `carg`. Macro precision must match complex input type.

Test/build signals: Tests should cover all quadrants, signed-zero combinations, infinities, NaNs, and agreement with `atan2l(cimagl(z), creall(z))`.
