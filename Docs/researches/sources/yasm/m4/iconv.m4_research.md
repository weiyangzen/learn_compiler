# Research: sources/yasm/m4/iconv.m4

## Purpose
Detects iconv availability and link requirements.

## Important APIs/Data Structures
Defines `AM_ICONV_LINKFLAGS_BODY`, `AM_ICONV_LINK`, `AM_ICONV`, and iconv header defaults support.

## Control Flow
Searches for libiconv flags, appends include flags, tests `iconv` in libc or libiconv, determines declaration style, and substitutes `LIBICONV`, `LTLIBICONV`, and `INCICONV`.

## Dependencies
Autoconf, lib-link macros, iconv headers/libraries, and canonical host data.

## Integration Points
Integrates gettext and charset conversion support with configure link flags.

## Risks
Risk is cross-compile guesses and libraries installed in nonstandard prefixes.

## Test/Build Signals
Signal is configure result for `am_cv_func_iconv` and substituted iconv variables.
