# Research: sources/newlib-cygwin/winsup/cygwin/math/cabsl.c

Purpose: Instantiates the generic complex absolute-value template for `long double complex`, exporting `cabsl`.

Important APIs/data structures: Defines `_NEW_COMPLEX_LDOUBLE 1`, includes `complex_internal.h`, and includes `cabs.def.h`, which emits the precision-specific `cabs` ABI function.

Control flow: This file has no independent algorithm; `cabs.def.h` extracts the real and imaginary parts and calls long-double `hypot`.

Dependencies: Depends on `complex_internal.h`, `cabs.def.h`, and the long-double `hypot` symbol selected by the macro layer.

Integration points: Provides the standard `cabsl` symbol for complex math callers and other complex functions needing magnitudes.

Risks: Macro ordering matters: `_NEW_COMPLEX_LDOUBLE` must be defined before `complex_internal.h`. Runtime behavior inherits `hypot` special-value handling.

Test/build signals: Build should export `cabsl`. Runtime tests should cover finite magnitudes, overflow-resistant cases, infinities, NaNs, and `long double complex` ABI compatibility.
