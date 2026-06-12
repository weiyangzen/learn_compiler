# Research: sources/yasm/m4/stdint_h.m4

## Purpose
Checks whether `<stdint.h>` exists cleanly and declares `uintmax_t`.

## Important APIs/Data Structures
Defines `gl_AC_HEADER_STDINT_H` and `HAVE_STDINT_H_WITH_UINTMAX`.

## Control Flow
Compiles code including `sys/types.h` and `stdint.h` with a `uintmax_t` variable, then defines availability.

## Dependencies
Autoconf compile checks and system integer headers.

## Integration Points
Integrates with uintmax/intmax portability macros and generated stdint headers.

## Risks
Risk is header conflicts or feature-test macros hiding declarations.

## Test/Build Signals
Signal is configure cache `gl_cv_header_stdint_h`.
