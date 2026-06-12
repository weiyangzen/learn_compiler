# Research: sources/yasm/m4/lib-prefix.m4

## Purpose
Adds command-line options and helper variables for external library installation prefixes.

## Important APIs/Data Structures
Defines `AC_LIB_ARG_WITH`, `AC_LIB_PREFIX`, `AC_LIB_PREPARE_PREFIX`, and related helpers.

## Control Flow
Processes `--with-lib-prefix`/package-specific prefix options, derives include/lib search paths, and prepares variables for link flag macros.

## Dependencies
Autoconf argument parsing and shell path handling.

## Integration Points
Integrates user-provided dependency prefixes with `lib-link.m4`.

## Risks
Risk is malformed prefix paths or ordering issues when several libraries provide overlapping headers.

## Test/Build Signals
Signal is configure recognizing prefix options and using them in subsequent checks.
