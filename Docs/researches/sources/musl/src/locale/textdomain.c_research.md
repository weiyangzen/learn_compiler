# Research: sources/musl/src/locale/textdomain.c

## Purpose
This file provides gettext domain binding stubs for textdomain, bindtextdomain, and bind_textdomain_codeset. Musl keeps these interfaces lightweight and returns stable defaults rather than maintaining a full domain registry here.

## Important APIs/data structures
This file is primarily data: it contains about 6 numeric entries and no local C function definitions in the listed source.

## Control flow
The function-level flow maps API selectors or format directives to locale data, applies bounds checks, and returns stable C-locale defaults when musl has no separate table for a category. Key branches cover alignment validation.

## Dependencies
Includes: <libintl.h>, <string.h>, <stdlib.h>, <errno.h>, <limits.h>. Notable external calls/macros visible in the file include malloc, memcpy, strlen.

## Integration points
Integration is through musl locale internals and public libc locale APIs. The file participates in LC_* category behavior, locale_t handling, gettext/message translation, collation, or nl_langinfo surfaces depending on its exported symbols.

## Risks
Locale category state is shared with public APIs, so fallback order, C/POSIX handling, and locale_t lifetime rules must remain compatible. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile with locale_impl.h and public locale headers available, with weak aliases resolving to the expected exported names. Test signals: C, POSIX, C.UTF-8, empty environment fallback, locale_t-specific calls, and invalid-name handling should produce stable results.
