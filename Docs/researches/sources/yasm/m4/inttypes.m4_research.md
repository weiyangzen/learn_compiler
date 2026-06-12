# Research: sources/yasm/m4/inttypes.m4

## Purpose
Checks whether `<inttypes.h>` exists and declares `uintmax_t` cleanly.

## Important APIs/Data Structures
Defines `gl_AC_HEADER_INTTYPES_H` and `HAVE_INTTYPES_H_WITH_UINTMAX`.

## Control Flow
Compiles code including `sys/types.h` and `inttypes.h` with a `uintmax_t` variable, then defines availability on success.

## Dependencies
Autoconf compile checks and system integer headers.

## Integration Points
Integrates with `intmax`, `uintmax_t`, and gettext portability macros.

## Risks
Risk is header conflicts on old platforms.

## Test/Build Signals
Signal is configure cache `gl_cv_header_inttypes_h`.
