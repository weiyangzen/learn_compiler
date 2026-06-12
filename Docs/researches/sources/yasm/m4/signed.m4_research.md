# Research: sources/yasm/m4/signed.m4

## Purpose
Checks whether the C compiler supports the `signed` keyword.

## Important APIs/Data Structures
Defines `bh_C_SIGNED` and may define `signed` to empty.

## Control Flow
Compiles `signed char x;`; if unsupported, configures a compatibility macro.

## Dependencies
Autoconf compile checks and C compiler syntax support.

## Integration Points
Integrates old-C-compiler portability into generated config headers.

## Risks
Risk is redefining a language keyword in unusual compiler modes.

## Test/Build Signals
Signal is configure cache `bh_cv_c_signed`.
