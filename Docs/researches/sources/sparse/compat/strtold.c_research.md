# Research: sources/sparse/compat/strtold.c

## Purpose
This shared implementation wraps C99 `strtold` behind sparse's compatibility API.

## Important APIs/data structures
It defines `string_to_ld(const char *nptr, char **endptr)` returning `long double`.

## Control flow
The function directly delegates to `strtold`.

## Dependencies
It depends on `<stdlib.h>` and platform `strtold` support.

## Integration points
Included by `compat-linux.c` and therefore by default Unix-like compatibility wrappers to parse long-double literals.

## Risks
Platforms without correct `strtold` must use a different compat file; otherwise compile or precision issues can occur.

## Test/build signals
Floating literal parsing validation, especially long-double constants, exercises this function.
