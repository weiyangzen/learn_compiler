# Research: sources/yasm/libyasm/strcasecmp.c

## Purpose

`strcasecmp.c` provides portable `yasm__strcasecmp()` and `yasm__strncasecmp()` wrappers for platforms with different case-insensitive string comparison APIs or none at all.

## Important APIs/Data Structures

The exported functions compare full strings or at most `n` characters. Conditional compilation delegates to `strcasecmp`, `stricmp`, `_stricmp`, `strcmpi`, or local loops using `tolower()`.

## Control Flow

Each function selects the platform implementation at compile time. The fallback walks unsigned-character views of the strings, compares lowercase characters, stops at mismatch, NUL, or count exhaustion, and returns the difference.

## Dependencies

The file depends on `util.h`, `<ctype.h>`, and configuration macros such as `HAVE_STRCASECMP`, `HAVE_STRICMP`, `HAVE__STRICMP`, and `HAVE_STRCMPI`.

## Integration Points

`section.c` uses `yasm__strcasecmp()` when validating debug-format keywords against object-format allowed lists. Other modules can use the `yasm__` wrapper without caring about platform naming.

## Risks

`tolower()` is called on values from `unsigned char *`, which avoids the common signed-char issue. Locale-sensitive behavior follows the platform `tolower()` or libc comparison implementation, so exact ordering may differ outside ASCII.

## Test and Build Signals

Signals include successful builds on POSIX and Windows-like platforms, matching results for equal strings with different case, prefix-limited comparisons, and module keyword matching independent of case where intended.
