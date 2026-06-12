# Research: sources/newlib-cygwin/newlib/libc/stdlib/rpmatch.c

## Purpose
Implements BSD/glibc `rpmatch`, classifying a response string as affirmative, negative, or unrecognized using locale-provided regular expressions.

## Important APIs/Data Structures
Exports `rpmatch(const char *)`. Uses two `regex_t` objects compiled from `nl_langinfo(YESEXPR)` and `nl_langinfo(NOEXPR)`.

## Control Flow
The function compiles the yes expression, then the no expression. It runs `regexec` against yes first, then no, returns `1`, `0`, or `-1`, and frees both regex objects.

## Dependencies
Uses `<langinfo.h>`, `<regex.h>`, `<stdlib.h>`, and C library regex/locale support.

## Integration Points
Provides locale-sensitive yes/no parsing for command-line or interactive utilities. Depends on locale data defining valid `YESEXPR` and `NOEXPR`.

## Risks
Regex compilation failure yields `-1`, indistinguishable from an unrecognized response. Locale expressions can be expensive or unexpected.

## Test/Build Signals
Tests should run in the C locale and at least one localized locale if available. Build requires regex and langinfo support.
