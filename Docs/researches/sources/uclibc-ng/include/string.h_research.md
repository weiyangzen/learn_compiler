# Research: sources/uclibc-ng/include/string.h

## Purpose

`string.h` declares ISO C string/memory functions plus POSIX, BSD, GNU, XSI, locale, error-string, and uClibc architecture-optimized extensions.

## Important APIs and Data Structures

APIs include memory primitives (`memcpy`, `memmove`, `memset`, `memcmp`, `memchr)`, `string copy/concat/compare/collation/search/tokenization/length/error functions`, `GNU rawmemchr`, `memrchr`, `strdupa`, `strcasestr`, `memmem`, `mempcpy`, `BSD legacy bcopy/bzero/bcmp/index/rindex`, `case-insensitive functions`, `strsep`, `strsignal`, `stpcpy`, `version compare`, `basename`, `and BSD strlcpy/strlcat`.

## Control Flow

Control flow is preprocessor-driven by feature macros and uClibc configuration. Some legacy names become macros to modern primitives depending on `__UCLIBC_SUSV3_LEGACY_MACROS__`; architecture-specific optimized declarations may be included for internal libc builds.

## Dependencies

Dependencies include `<features.h>`, `<stddef.h>`, `optional <xlocale.h>`, `and internal architecture string headers under _LIBC` optimization settings.

## Integration Points

It integrates with libc string implementation files, compiler builtins, nearly all C code, regex/regexp helpers, and BSD/GNU portability layers.

## Risks

Risks include overlap misuse with `memcpy`, nonstandard extensions, macro/function duality for legacy APIs, locale feature gates, and architecture-optimized header divergence.

## Test and Build Signals

Signals include compile tests under strict/POSIX/GNU/BSD modes, string/memory conformance suites, fortified/builtin interaction checks, and architecture-specific optimized build tests.
