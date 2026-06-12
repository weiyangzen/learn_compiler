# Research: sources/yasm/m4/printf-posix.m4

## Purpose
Checks whether `printf` supports POSIX positional parameters.

## Important APIs/Data Structures
Defines `gt_PRINTF_POSIX` and `HAVE_POSIX_PRINTF`.

## Control Flow
Runs or guesses a program using `%2$d %1$d` formatting and defines support when output is correct.

## Dependencies
Autoconf run checks, C compiler, and libc `printf`.

## Integration Points
Integrates gettext format-string handling with libc capabilities.

## Risks
Risk is cross-compile guesses and platform-specific printf quirks.

## Test/Build Signals
Signal is configure cache `gt_cv_func_printf_posix`.
