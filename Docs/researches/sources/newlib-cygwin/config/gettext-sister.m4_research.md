# Research: sources/newlib-cygwin/config/gettext-sister.m4

## Purpose
`config/gettext-sister.m4` reuses configuration results from a sibling `intl` directory instead of repeating gettext/NLS probes in every subdirectory.

## Important APIs/data structures
It defines `ZW_GNU_GETTEXT_SISTER_DIR([intl-dir])`. Substituted variables include `USE_NLS`, `LIBINTL`, `LIBINTL_DEP`, `INCINTL`, `XGETTEXT`, `GMSGFMT`, `POSUB`, `CATALOGS`, `LINGUAS`, and `DATADIRNAME`. It can define `ENABLE_NLS`.

## Control flow
The macro initializes NLS variables to disabled defaults, sources `config.intl` from the sibling directory when present, reports whether NLS is requested, defines `ENABLE_NLS` if active, scans `po/*.gmo` and `po/*.po`, filters by the user's `LINGUAS`, and substitutes catalog-related variables.

## Dependencies
It depends on Autoconf, a sibling `intl/config.intl` shell fragment, source `po` directories, shell globbing, and `sed`.

## Integration points
Subdirectory configure scripts use this macro to share gettext setup from the top-level or sibling intl build while still generating local substitutions for `po/Make-in`.

## Risks
Sourcing `config.intl` trusts that file as shell code. Shell globs need explicit filtering for unmatched patterns, which this macro handles. Language matching via shell patterns can be imprecise for similarly named locales.

## Test/build signals
Configure should report whether NLS is requested and list catalogs to install. Generated makefiles should contain the expected `LIBINTL`, `INCINTL`, `CATALOGS`, and `LINGUAS` values.
