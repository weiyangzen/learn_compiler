# Research: sources/newlib-cygwin/newlib/libm/ld80/s_logl.c

## Purpose
Implements long-double logarithm entry points `log1pl`, `logl`, `log10l`, and `log2l` for Intel 80-bit format with table-centered range reduction.

## Important APIs/Data Structures
Exports `log1pl`, `logl`, `log10l`, and `log2l`. Important data are interval table `T`, optional correction table `U`, polynomial coefficients `P2` through `P8`, and macros `INTERVALS`, `LOG2_INTERVALS`, `TSIZE`, `G`, `F_hi`, `F_lo`, `ln2_hi`, and `ln2_lo`.

## Control Flow
The routines decompose inputs into significand and exponent, choose a table center, compute a small correction, evaluate the minimax log polynomial, and combine high/low table values with exponent-scaled log constants. `log1pl` adds close-to-zero and domain-edge handling; `log10l` and `log2l` rescale the shared result.

## Dependencies
Depends on `<sys/cdefs.h>`, `<assert.h>`, `<fenv.h>`, `<ieeefp.h>`, `"../ld/fpmath.h"`, `"math.h"`, `"../ld/math_private.h"`. It uses ld80 layout helpers, math-private return/precision macros, and optional DEBUG assertions/fenv checks.

## Integration Points
Supplies public long-double log-family symbols for ld80 newlib and shares table conventions with double/long-double fdlibm-derived code.

## Risks
High/low cancellation near one, subnormal normalization, negative zero/domain handling, and table integrity are the main risks. i386 precision behavior and struct-return macros are also configuration-sensitive.

## Test/Build Signals
Build signal is successful ld80 compilation. Tests should cover `x` near 1, zero, negative values, subnormals, infinities, NaNs, exact powers of two, and base-10/base-2 scaling accuracy.
