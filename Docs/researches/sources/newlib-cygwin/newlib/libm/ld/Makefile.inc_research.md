# Research: sources/newlib-cygwin/newlib/libm/ld/Makefile.inc

## Purpose
This makefile fragment registers the long-double libm source set with Newlib's build. It gates these fdlibm/FreeBSD-derived functions on `HAVE_LONG_DOUBLE` and applies math-specific compiler flags.

## Important APIs/Data Structures
The key variables are `%C%_lsrc`, `libm_a_CFLAGS_%C%`, and `libm_a_SOURCES`. The long-double source list includes `e_acoshl.c`, `e_acosl.c`, `e_asinl.c`, `e_atan2l.c`, `e_atanhl.c`, `e_coshl.c`, `e_fmodl.c`, `e_lgammal.c`, `e_remainderl.c`, `e_sinhl.c`, `s_asinhl.c`, `s_atanl.c`, `s_cbrtl.c`, `s_ceill.c`, `s_copysignl.c`, `s_cosl.c`, `s_fabsl.c`, `fdiml.c`, `s_floorl.c`, `s_fmal.c`, `s_fmaxl.c`, `s_fminl.c`, `s_frexpl.c`, `s_ilogbl.c`, `s_llrintl.c`, `s_llroundl.c`, `s_logbl.c`, `s_lrint.c`, `s_lrintl.c`, `s_lround.c`, `s_lroundl.c`, `s_modfl.c`, `s_nearbyintl.c`, `s_nextafterl.c`, `s_nexttoward.c`, `s_nexttowardf.c`, `s_remquol.c`, `s_rintl.c`, `s_roundl.c`, `scalblnl.c`, `s_scalbnl.c`, `s_sinl.c`, `s_tanhl.c`, `s_tanl.c`, `s_truncl.c`.

## Control Flow
During libm build generation, the fragment collects long-double sources into `%C%_lsrc`, sets `-fbuiltin -fno-math-errno`, and appends the source list only inside the `HAVE_LONG_DOUBLE` conditional.

## Dependencies
It depends on Newlib's automake fragments, the `HAVE_LONG_DOUBLE` configure result, and the source/header files in `newlib/libm/ld`, `ld80`, and `ld128` selected by precision-specific headers.

## Integration Points
This fragment is how long-double symbols enter `libm.a`. It integrates with public `<math.h>` declarations and the architecture-specific long-double format helpers used by the listed files.

## Risks
If `HAVE_LONG_DOUBLE` or source lists are wrong, long-double APIs may be missing or built for unsupported formats. Compiler flag changes can affect exception/errno behavior expected by fdlibm-derived algorithms.

## Test/Build Signals
A successful configured build with `HAVE_LONG_DOUBLE` should compile every listed source and export the corresponding long-double math symbols. Tests should exercise both 80-bit and 128-bit long-double configurations where supported.
