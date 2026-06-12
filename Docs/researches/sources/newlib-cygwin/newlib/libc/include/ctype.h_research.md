# Research: sources/newlib-cygwin/newlib/libc/include/ctype.h

## Purpose
This header declares and macro-implements character classification and case conversion APIs. It supports standard C, POSIX locale-specific variants, and miscellaneous ASCII helpers.

## Important APIs/data structures
It declares `isalnum`, `isalpha`, `iscntrl`, `isdigit`, `isgraph`, `islower`, `isprint`, `ispunct`, `isspace`, `isupper`, `isxdigit`, `tolower`, `toupper`, and `isblank`. Feature-gated APIs include `_l` locale variants, `isascii`, and `toascii`. Classification masks include `_U`, `_L`, `_N`, `_S`, `_P`, `_C`, `_X`, and `_B`; lookup uses `_ctype_` or locale pointers.

## Control flow
For C builds, many APIs are macros that index the active ctype table and test bit masks. GCC-specific macros capture arguments once for `isblank`, `toupper`, and `tolower`. Locale-specific macros use `__locale_ctype_ptr_l`.

## Dependencies
It includes `_ansi.h`, `sys/cdefs.h`, and conditionally `sys/_locale.h`.

## Integration points
`aliasesi.c` uses `tolower` and whitespace classification from this header. Locale-aware libc code can provide `__locale_ctype_ptr` and `_l` behavior when locale info is enabled.

## Risks
The macros expect arguments representable as `unsigned char` or `EOF`; misuse with negative `char` values is intentionally made warn-prone but still risky. Extended charset configuration disables simple ASCII case macros.

## Test/build signals
Tests should cover EOF, all unsigned-byte values, locale-specific variants, ASCII helpers, and macro/function behavior under C and C++ compilation.
