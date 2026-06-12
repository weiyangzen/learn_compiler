# Research: sources/yasm/tools/re2c/substr.h

## Purpose
`substr.h` defines slice and owned-string helpers for the embedded re2c parser.

## Important APIs/Data Structures
- `SubStr` stores `char *str` and `unsigned int len` without requiring NUL termination.
- Static initializers/allocators exist for `unsigned char *` and `char *` sources.
- `Str` is a typedef alias of `SubStr` used to signal ownership.
- `SubStr_delete(x)` frees only the wrapper.

## Control Flow
Inline functions initialize or allocate wrappers and copy pointer/length pairs. Deep-copy and output behavior is implemented in `substr.c`.

## Dependencies
It includes standard I/O/stdlib and `basics.h`.

## Integration Points
`token.h`, `parse.h`, scanner helpers, and regex actions all use this type to avoid copying scanner-buffer slices unless a persistent symbol or token is needed.

## Risks
The alias between borrowed `SubStr` and owned `Str` relies on caller discipline. `SubStr_new_copy()` is a shallow copy despite its name, which can be surprising.

## Test/Build Signals
Compilation validates inline use across translation units. Runtime memory tests should distinguish borrowed scanner tokens from owned symbol/action strings.
