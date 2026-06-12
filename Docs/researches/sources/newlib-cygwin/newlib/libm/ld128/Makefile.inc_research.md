# Research: sources/newlib-cygwin/newlib/libm/ld128/Makefile.inc

## Purpose
Defines the ld128 long-double libm source list and compilation flags for newlib's build system.

## Important APIs/Data Structures
The `%C%_lsrc` make variable lists ld128 sources such as `e_powl.c`, `s_erfl.c`, `s_exp2l.c`, kernels, and `sinpi`/`cospi` implementations. `libm_a_CFLAGS_%C%` enables `-fbuiltin -fno-math-errno`.

## Control Flow
When `HAVE_LONG_DOUBLE` is true, the source list is appended to `libm_a_SOURCES`. Documentation variables `LIBM_CHEWOUT_FILES` and `LIBM_CHAPTERS` are present but empty.

## Dependencies
Depends on the surrounding automake/newlib make fragment conventions for `%C%` and `%D%` substitution and the `HAVE_LONG_DOUBLE` conditional.

## Integration Points
Controls which ld128 files enter `libm.a`; headers such as `e_rem_pio2l.h` and `k_expl.h` are not listed because they are included by sources.

## Risks
Omitting a public source from `%C%_lsrc` leaves the corresponding symbol unavailable for ld128 builds. Adding headers to the source list would be incorrect.

## Test/Build Signals
Build validation should confirm `HAVE_LONG_DOUBLE` ld128 configurations compile these sources and apply the listed C flags without duplicate symbols.
