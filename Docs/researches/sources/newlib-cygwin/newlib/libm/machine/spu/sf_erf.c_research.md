# Research: sources/newlib-cygwin/newlib/libm/machine/spu/sf_erf.c

## Purpose
Implements the SPU single-precision public libm entry for error function as a scalar entry shim over the SPU header implementation.

## Important APIs/Data Structures
Exports `erff`, `erfcf`. The source is intentionally small; it includes `math.h`, `headers/erff.h`, `headers/erfcf.h` and forwards to the matching internal helper when one is visible in the listed file.

## Control Flow
Control flow is a direct call-through: receive public arguments, call the underscored SPU helper from `headers/...`, and return the extracted scalar result.

## Dependencies
Depends on `math.h`, `headers/erff.h`, `headers/erfcf.h`. Observed internal calls/macros include `_erff`, `_erfcf`.

## Integration Points
This file supplies the architecture-specific symbol that the libm build links for SPU targets. It integrates with the SPU header directory for actual algorithms and with `<math.h>` for public declarations.

## Risks
The main risk is mismatch between the public signature and the internal helper signature, especially for float-vs-double and integer-returning functions. Wrapper files also rely on the header implementation preserving IEEE corner cases and any required `errno` side effects.

## Test/Build Signals
Build signal is that the SPU machine libm object compiles and exports the expected symbol. Runtime tests should compare the public function against known libm values and should include NaN, infinity, signed zero, and rounding-sensitive cases where applicable.

## Source Notes
The listed source has 19 lines. Local includes: `math.h`, `headers/erff.h`, `headers/erfcf.h`. Local exported/defined functions detected: `erff`, `erfcf`.

