# Research: sources/uclibc-ng/include/libintl.h

## Purpose
Provides gettext/libintl-compatible declarations and, by default, no-op macros for builds where native language support is disabled or folded into libc.

## Important APIs/Data Structures
Declares `gettext`, `dgettext`, `dcgettext`, `plural forms ngettext`, `dngettext`, `dcngettext`, `and domain binding functions textdomain`, `bindtextdomain`, `and bind_textdomain_codeset. Defines gettext_noop(X)` as identity.

## Control Flow
Unless `LIBINTL_NO_MACROS` is defined, public gettext functions are macro-expanded to return original strings, choose singular/plural by `n == 1`, ignore domain/category arguments, and set `DISABLE_NLS`.

## Dependencies
Includes `<locale.h>` at the end to expose locale constants expected by GNU-compatible consumers.

## Integration Points
Used by autoconf-style probes and applications expecting `<libintl.h>`. The no-op macros allow code to compile without a separate `libintl`.

## Risks
Macro implementations can mask real function symbols and alter configure results. `dngettext`/`dcngettext` use comma expressions for ignored args, so side effects in domain/category arguments still occur.

## Test/Build Signals
Compile with and without `LIBINTL_NO_MACROS`; verify `ngettext("a","b",1)` and `ngettext(...,2)` macro behavior and availability of `LC_MESSAGES` via `<locale.h>`.
