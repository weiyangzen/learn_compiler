# Research: sources/uclibc-ng/include/stdlib.h

## Purpose

`stdlib.h` declares the broad ISO C/POSIX utility API surface: numeric conversion, random numbers, allocation, process termination, environment mutation, temporary files, sorting/searching, arithmetic helpers, multibyte conversion, pty helpers, and miscellaneous extensions.

## Important APIs and Data Structures

Important types include `div_t`, `ldiv_t`, `lldiv_t`, `struct random_data`, `struct drand48_data`, `comparator typedefs`, `and wait-status compatibility helpers. APIs include atoi/strto*`, `locale variants`, `random/rand/drand48 families`, `malloc/calloc/realloc/free`, `aligned allocation`, `abort/atexit/exit`, `environment functions`, `mkstemp/mkdtemp variants`, `system`, `realpath`, `bsearch`, `qsort`, `abs/div families`, `multibyte conversion`, `getsubopt`, `pty functions`, `and getloadavg`.

## Control Flow

Header control flow is dense: partial inclusion can expose only `malloc`/`calloc`; full inclusion gates APIs by C standard, POSIX, BSD, GNU, XOPEN, uClibc feature switches, floating-point, wchar, large-file, and dynamic-atexit configuration.

## Dependencies

Dependencies include `<features.h>`, `<stddef.h>`, `optional wait-status bits`, `<sys/types.h>`, `<alloca.h>`, and feature-specific locale/pty support.

## Integration Points

It integrates with nearly all C programs plus libc allocation, process, environment, random, and conversion implementations.

## Risks

Risks include feature-gated declarations, large-file redirects for temp-file APIs, unsafe legacy temp-name functions, allocation ownership, environment global-state races, and optional floating/wchar/pty support.

## Test and Build Signals

Signals include libc conformance tests across C/POSIX feature modes, allocation and conversion tests, random sequence/reentrant-state tests, and large-file/temp-file compile variants.
