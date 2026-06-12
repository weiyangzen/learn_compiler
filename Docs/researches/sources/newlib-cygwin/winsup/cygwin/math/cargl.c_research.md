# Research: sources/newlib-cygwin/winsup/cygwin/math/cargl.c

Purpose: Instantiates the generic complex argument template for `long double complex`, exporting `cargl`.

Important APIs/data structures: Defines `_NEW_COMPLEX_LDOUBLE 1`, includes `complex_internal.h`, and then includes `carg.def.h`.

Control flow: This file has no independent algorithm; the included template computes `atan2(imag, real)` for the long-double complex input.

Dependencies: Depends on `complex_internal.h`, `carg.def.h`, and `atan2l`.

Integration points: Provides `cargl` for standard complex math callers and for code converting complex values to polar form.

Risks: Behavior tracks `atan2l`, including signed zero and infinity handling. Incorrect macro setup would instantiate the wrong ABI name or precision.

Test/build signals: Build should export `cargl`. Runtime tests should cover quadrants, axes, signed zeros, infinities, NaNs, and consistency with `atan2l`.
