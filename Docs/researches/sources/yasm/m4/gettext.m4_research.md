# Research: sources/yasm/m4/gettext.m4

## Purpose
Provides the main GNU gettext detection and setup macro.

## Important APIs/Data Structures
Defines `AM_GNU_GETTEXT`, `AM_GNU_GETTEXT_NEED`, `AM_GNU_GETTEXT_VERSION`, `AM_GNU_GETTEXT_REQUIRE_VERSION`, and supporting `gt_*` macros.

## Control Flow
The macro validates arguments, initializes NLS/PO prerequisites, checks gettext in libc and libintl, accounts for iconv/thread dependencies, sets substitutions such as `LIBINTL`, and chooses external, libc, or included intl support.

## Dependencies
Autoconf, gettext headers/libraries, iconv link flags, NLS and PO macros.

## Integration Points
Integrates translation support into configure and generated makefiles.

## Risks
Risk is complex cross-platform link probing and tight coupling with gettext macro versions.

## Test/Build Signals
Signal is configure choosing a gettext source and substituting library flags.
