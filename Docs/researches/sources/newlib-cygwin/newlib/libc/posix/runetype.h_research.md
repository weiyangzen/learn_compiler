# Research: sources/newlib-cygwin/newlib/libc/posix/runetype.h

## Purpose
`runetype.h` defines BSD-style rune type and locale data structures for character classification, case mapping, and multibyte conversion support.

## Important APIs/data structures
It defines `rune_t`, `_CACHED_RUNES`, `_CRMASK`, `_RuneEntry`, `_RuneRange`, and `_RuneLocale`. `_RuneLocale` stores magic and encoding names, `sgetrune`/`sputrune` conversion hooks, `invalid_rune`, cached classification and case maps for low runes, extended ranges for larger runes, and encoding-specific variable data. It declares `_DefaultRuneLocale` and `_CurrentRuneLocale`.

## Control flow
There is no runtime control flow. The header supplies structure definitions and constants used by locale code to look up cached and extended rune data.

## Dependencies
The header includes `<stddef.h>`, `<sys/cdefs.h>`, and `<machine/ansi.h>`. It uses `_BSD_RUNE_T_` when provided by the machine ABI, otherwise defaults `rune_t` to `int`.

## Integration points
`rune.h` builds macros and declarations on top of this file. Collation and locale code use `_CurrentRuneLocale` to interpret character data and case/class mappings.

## Risks
Structure layout is effectively a file-format and ABI contract for rune locale data. `_CACHED_RUNES` must remain a power of two as noted. Changing `rune_t` size or range structure layout can break existing locale assets or compiled consumers.

## Test/build signals
Build signals include consistent `rune_t` typedef selection across machine headers. Locale tests should verify cached runes, extended ranges, upper/lower mappings, invalid rune handling, and loading data with `_RUNE_MAGIC_1`.
