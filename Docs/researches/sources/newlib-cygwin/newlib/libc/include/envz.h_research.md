# Research: sources/newlib-cygwin/newlib/libc/include/envz.h

## Purpose
This header declares GNU-style envz helpers for flat NUL-separated environment name/value lists.

## Important APIs/data structures
It declares `envz_entry`, `envz_get`, `envz_add`, `envz_merge`, `envz_remove`, and `envz_strip`. The APIs operate on `char **envz`, `size_t *envz_len`, and `name`/`value` strings, returning `error_t` for mutating operations.

## Control flow
There is no runtime flow in the header. The declared functions search, add, merge, remove, and strip envz entries in implementation files.

## Dependencies
It includes `errno.h` and `sys/types.h`.

## Integration points
The envz API builds on the same flat-buffer concept as `argz.h`, specialized for environment-style entries.

## Risks
Mutating functions can reallocate buffers and invalidate old pointers. The implementation assumes `sizeof(char) == 1`.

## Test/build signals
Tests should cover entries with and without values, merge override behavior, stripping null-value entries, and allocation failure paths.
