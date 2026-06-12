# Research: sources/newlib-cygwin/newlib/libm/machine/spu/sf_fpclassify.c

## Purpose
Implements the SPU single-precision public libm entry for floating classification as a scalar entry shim over the SPU header implementation.

## Important APIs/Data Structures
Exports `__fpclassifyf`. The source is intentionally small; it includes `fdlibm.h` and forwards to the matching internal helper when one is visible in the listed file.

## Control Flow
Control flow is minimal and local to this translation unit; any numeric branching is delegated to the included SPU implementation header.

## Dependencies
Depends on `fdlibm.h`. Observed internal calls/macros include `GET_FLOAT_WORD`.

## Integration Points
This file supplies the architecture-specific symbol that the libm build links for SPU targets. It integrates with the SPU header directory for actual algorithms and with `<math.h>` for public declarations.

## Risks
The main risk is mismatch between the public signature and the internal helper signature, especially for float-vs-double and integer-returning functions. Wrapper files also rely on the header implementation preserving IEEE corner cases and any required `errno` side effects.

## Test/Build Signals
Build signal is that the SPU machine libm object compiles and exports the expected symbol. Runtime tests should compare the public function against known libm values and should include NaN, infinity, signed zero, and rounding-sensitive cases where applicable.

## Source Notes
The listed source has 25 lines. Local includes: `fdlibm.h`. Local exported/defined functions detected: `__fpclassifyf`.

