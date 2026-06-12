# Research: sources/newlib-cygwin/newlib/libc/include/glob.h

## Purpose
This header declares pathname glob expansion and the `glob_t` result/control structure.

## Important APIs/data structures
`glob_t` stores counts, offsets, flags, path vector, error callback, and alternate directory/stat function hooks. Flags include `GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_ERR`, `GLOB_MARK`, `GLOB_NOCHECK`, `GLOB_NOSORT`, `GLOB_ALTDIRFUNC`, `GLOB_BRACE`, `GLOB_MAGCHAR`, `GLOB_NOMAGIC`, `GLOB_QUOTE`, `GLOB_TILDE`, and `GLOB_LIMIT`. Error returns include `GLOB_NOSPACE`, `GLOB_ABEND`, and `GLOB_NOMATCH`.

## Control flow
There is no header runtime flow. Implementations expand patterns, optionally use alternate directory functions, populate `glob_t`, and release results through `globfree`.

## Dependencies
It includes `sys/cdefs.h` and forward-declares `struct stat`; it references `struct dirent` in callback types.

## Integration points
Shell-like utilities and libraries include this header for wildcard expansion. `fnmatch.h`, directory APIs, and stat APIs are natural implementation dependencies.

## Risks
Alternate directory callbacks must match expected semantics and lifetimes. Expansion can allocate many paths, so `GLOB_LIMIT` and error handling are important.

## Test/build signals
Tests should cover matches, no matches, sorting, append/offets, alternate directory functions, braces, tilde expansion, quoted metacharacters, and cleanup via `globfree`.
