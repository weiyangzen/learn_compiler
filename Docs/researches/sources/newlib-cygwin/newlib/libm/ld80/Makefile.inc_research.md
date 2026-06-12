# Research: sources/newlib-cygwin/newlib/libm/ld80/Makefile.inc

## Purpose
Defines the ld80 long-double libm source list and per-directory compilation flags.

## Important APIs/Data Structures
The `%C%_lsrc` variable lists ld80 sources including `b_tgammal.c`, `e_powl.c`, `s_erfl.c`, exponential/logarithm files, sinpi/cospi files, inverse trig constants, and trig kernels. `libm_a_CFLAGS_%C%` sets `-fbuiltin -fno-math-errno`.

## Control Flow
The listed sources are appended to `libm_a_SOURCES` only under `if HAVE_LONG_DOUBLE`.

## Dependencies
Depends on newlib make-fragment substitution for `%C%` and `%D%`, and on the `HAVE_LONG_DOUBLE` configure conditional.

## Integration Points
Controls which 80-bit long-double objects enter `libm.a`; support headers are included by these sources rather than listed as compilation units.

## Risks
Source-list drift can omit symbols or create duplicate definitions. The list includes `s_exp2l.c`, `s_expl.c`, and `s_logl.c`, so those files must exist for ld80 builds even though not all were in this work item.

## Test/Build Signals
Build validation should confirm all `%C%_lsrc` files compile under `HAVE_LONG_DOUBLE` and receive the intended C flags.
