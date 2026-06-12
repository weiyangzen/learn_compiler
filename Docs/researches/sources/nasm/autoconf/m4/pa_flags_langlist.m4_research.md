# Research: sources/nasm/autoconf/m4/pa_flags_langlist.m4

## Purpose
Maps a flag variable name to the Autoconf languages affected by that variable.

## Important APIs/data structures
Defines `PA_FLAGS_LANGLIST(flagvar)`.

## Control flow
Pure m4 `m4_case` returns language lists for `CPPFLAGS`, language-specific flags, `LDFLAGS`, or the current language by default.

## Dependencies
Uses Autoconf language names and `_AC_LANG`.

## Integration points
Used by `PA_ADD_FLAGS` to decide which language contexts must accept a flag before adding it.

## Risks
Unknown flag variables fall back to only the current language, which may be too narrow for multi-language projects.

## Test/build signals
Configure probes should push all relevant seen languages for shared variables like `CPPFLAGS` and `LDFLAGS`.
