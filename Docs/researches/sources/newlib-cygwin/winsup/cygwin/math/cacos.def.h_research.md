# Research: sources/newlib-cygwin/winsup/cygwin/math/cacos.def.h

Purpose: Provides a type-generic complex arccosine implementation using the Annex G relationship to complex arcsine.

Important APIs/data structures: Defines `__FLT_ABI(cacos)(__FLT_TYPE __complex__ z)`. It uses `__FLT_ABI(casin)` and the constant `__FLT_PI_2`.

Control flow: Calls `casin(z)` into `x`, then returns a complex value whose real part is `pi/2 - real(x)` and imaginary part is `-imag(x)`.

Dependencies: Requires `complex_internal.h` macro definitions and a compatible `casin` implementation to be visible in the including translation unit or link unit.

Integration points: `cacosl.c` includes this after `cacosh.def.h` and `complex_internal.h` to instantiate long-double complex arccosine.

Risks: Correct branch cuts and special-value behavior depend on `casin`. Constants must be precision-appropriate. Any sign error in the imaginary part would break the Annex G identity.

Test/build signals: Tests should cover real-domain values, complex quadrants, branch cuts, infinities, NaNs, and identity checks against `cos(cacos(z))`.
