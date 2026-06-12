# Research: sources/yasm/m4/intdiv0.m4

## Purpose
Checks whether integer division by zero raises SIGFPE.

## Important APIs/Data Structures
Defines `gt_INTDIV0` and `INTDIV0_RAISES_SIGFPE`.

## Control Flow
Runs or cross-compile-guesses a small program with signal handlers for division by zero and defines a config symbol if SIGFPE behavior is present.

## Dependencies
Autoconf run checks, compiler, host canonicalization, and signal headers.

## Integration Points
Integrates gettext/libintl portability code that may need integer exception behavior.

## Risks
Risk is unsafe runtime probe, cross-compile guesses, and platform-specific signals like SIGTRAP/SIGILL.

## Test/Build Signals
Signal is configure cache `gt_cv_int_divbyzero_sigfpe`.
