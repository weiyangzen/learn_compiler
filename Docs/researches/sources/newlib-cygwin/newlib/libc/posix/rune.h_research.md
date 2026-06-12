# Research: sources/newlib-cygwin/newlib/libc/posix/rune.h

## Purpose
`rune.h` declares BSD-style rune and multibyte-locale helpers used by Newlib's POSIX locale and collation code.

## Important APIs/data structures
The header defines `_PATH_LOCALE`, `_INVALID_RUNE`, function-pointer aliases `__sgetrune` and `__sputrune`, and macros `sgetrune` and `sputrune` that call the current rune locale's conversion functions. It declares `mbrune`, `mbrrune`, `mbmb`, `fgetrune`, `fputrune`, `fungetrune`, `setrunelocale`, and `setinvalidrune`.

## Control flow
There is no direct runtime control flow. The macros dispatch through `_CurrentRuneLocale` function pointers at runtime when used.

## Dependencies
The header includes private `runetype.h` and `<stdio.h>`. It depends on `_CurrentRuneLocale` and `_DefaultRuneLocale` declarations from `runetype.h` and on implementations of the declared functions elsewhere in the locale subsystem.

## Integration points
`collate.c` includes this header while loading locale data. Other BSD-derived locale and multibyte code use it to interpret encoded byte strings as `rune_t` values.

## Risks
The macros dereference `_CurrentRuneLocale` without NULL checks, so locale initialization must establish a valid current locale. `_PATH_LOCALE` is hardcoded and may not match embedded target filesystem layouts. These declarations are private-ish and may not represent a complete modern multibyte API.

## Test/build signals
Build signals include successful inclusion by collation and locale sources. Runtime tests should set rune locales, convert valid and invalid multibyte sequences, and verify `_INVALID_RUNE` behavior.
