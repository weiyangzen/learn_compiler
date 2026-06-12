# Research: sources/yasm/m4/codeset.m4

## Purpose
Checks for `nl_langinfo(CODESET)` support.

## Important APIs/Data Structures
Defines `AM_LANGINFO_CODESET` and `HAVE_LANGINFO_CODESET` when available.

## Control Flow
The macro links a small program including `langinfo.h` and using `nl_langinfo(CODESET)`, then defines a config symbol on success.

## Dependencies
Autoconf link checks and system locale headers.

## Integration Points
Integrates gettext/locale support with platform feature detection.

## Risks
Risk is link-only detection missing runtime locale behavior.

## Test/Build Signals
Signal is configure cache `am_cv_langinfo_codeset` and generated config define.
