# Research: sources/newlib-cygwin/config/intdiv0.m4

## Purpose

`intdiv0.m4` determines whether integer division by zero raises `SIGFPE`. Gettext runtime code uses this to model platform arithmetic exceptions and avoid incorrect assumptions around generated plural-form evaluation.

## Important APIs and Data Structures

- `gt_INTDIV0` is the only macro.
- `gt_cv_int_divbyzero_sigfpe` caches the result.
- `INTDIV0_RAISES_SIGFPE` is defined as `1` or `0`.

## Control Flow

The macro requires a C compiler and canonical host. It runs a test program that installs signal handlers, performs division by zero, and exits successfully only for `SIGFPE`; it also treats known platform alternatives such as `SIGTRAP` on IRIX/AIX and `SIGILL` on Linux/SPARC as success for the intended trap behavior. When cross-compiling, it guesses from `host_cpu`.

## Dependencies

It depends on `AC_PROG_CC`, `AC_CANONICAL_HOST`, `AC_TRY_RUN`, `<stdlib.h>`, `<signal.h>`, and host CPU naming.

## Integration Points

`AM_INTL_SUBDIR` requires this macro for gettext runtime configuration. The define is consumed by generated config headers and C code that needs to know whether division-by-zero traps.

## Risks

Cross-compile results are guesses and can be wrong for unusual CPUs or emulation environments. Optimizing compilers may treat division by zero as undefined behavior, so the test relies on volatile-looking global variables and historical Autoconf behavior. Signal behavior can vary with compiler options such as AIX `xlc -qcheck`.

## Test and Build Signals

Configure output should show the division-by-zero check or a clear guessed result in cross builds. Runtime-sensitive gettext tests around plural expression error behavior are the strongest validation signal.
