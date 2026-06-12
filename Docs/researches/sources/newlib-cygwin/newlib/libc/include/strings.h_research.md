# Research: sources/newlib-cygwin/newlib/libc/include/strings.h

## Purpose
This header declares BSD/POSIX legacy string utilities and case-insensitive comparisons.

## Important APIs/data structures
It typedefs `size_t` if needed and declares `bcmp`, `bcopy`, `bzero`, `explicit_bzero`, `ffs`, `ffsl`, `ffsll`, `fls`, `flsl`, `flsll`, `index`, `rindex`, `strcasecmp`, `strncasecmp`, and locale-aware case comparisons.

## Control flow
Feature visibility gates legacy BSD/POSIX names, bit-scan extensions, and locale-aware functions. Fortify wrappers from `<ssp/strings.h>` are included when enabled.

## Dependencies
It includes `<sys/cdefs.h>`, `<sys/_types.h>`, optionally `<sys/_locale.h>`, and optionally `<ssp/strings.h>`.

## Integration points
`string.h` can include this header to expose legacy functions. Compatibility code often relies on `index`/`rindex` aliases and `b*` memory functions.

## Risks
Legacy APIs have overlapping semantics with modern `<string.h>` functions but different names and, for `bcopy`, different argument order. Feature visibility must avoid polluting strict C namespaces.

## Test/build signals
Tests should validate case-insensitive comparisons, bit position functions, legacy copy/zero behavior, locale variants, and fortify behavior for `bcopy` and `bzero`.
