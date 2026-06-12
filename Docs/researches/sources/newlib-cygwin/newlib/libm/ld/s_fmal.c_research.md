# Research: sources/newlib-cygwin/newlib/libm/ld/s_fmal.c

## Purpose
This source implements long-double fused multiply-add for Newlib's long-double math library. It is part of the fdlibm/FreeBSD-derived `ld` implementation set.

## Important APIs/Data Structures
The primary function(s) defined here are `dd_add`, `add_adjusted`, `add_and_denormalize`, `dd_mul`, `fmal`. Private constants/macros include `split`, `split`. It includes `<sys/cdefs.h>`, `<fenv.h>`, `<float.h>`, `<math.h>`, `"fpmath.h"` and calls `__FBSDID`, `nextafterl`, `ldexp`, `isfinite`, `frexpl`, `fegetround`, `feraiseexcept`, `isnormal`, `ldexpl`, `copysignl`, `fesetround`, `ilogbl`.

## Control Flow
The implementation computes a fused multiply-add result using long-double arithmetic support and classification paths that preserve single-rounding expectations where the target format allows.

## Dependencies
The implementation depends on private long-double representation headers such as `math_private.h`, `fpmath.h`, `invtrig.h`, or `k_expl.h` as included, plus public `<math.h>`/`<float.h>` contracts. It may call sibling libm kernels and scalar helpers listed above.

## Integration Points
The symbol is added to `libm.a` through `newlib/libm/ld/Makefile.inc` when `HAVE_LONG_DOUBLE` is enabled. It integrates with public `<math.h>` declarations and with format-specific `ld80` or `ld128` support selected by private headers.

## Risks
Long-double behavior is highly target-format-sensitive. Risks include incorrect handling of subnormals, signed zeros, NaNs, infinities, floating-point exceptions, current rounding mode, and integer overflow for conversion functions.

## Test/Build Signals
Build signals are successful compilation under supported `LDBL_MANT_DIG` formats. Test signals should compare ordinary values and boundary cases against a trusted libm, including endpoints, huge values, subnormals, NaNs, infinities, signed zeros, and rounding-mode-sensitive cases where relevant.
