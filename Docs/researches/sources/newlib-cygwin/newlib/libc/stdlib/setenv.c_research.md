# Research: sources/newlib-cygwin/newlib/libc/stdlib/setenv.c

## Purpose
Provides public non-reentrant `setenv` and `unsetenv` wrappers.

## Important APIs/Data Structures
Exports `setenv(const char *, const char *, int)` and `unsetenv(const char *)` unless `_REENT_ONLY`.

## Control Flow
Both functions immediately delegate to `_setenv_r(_REENT, ...)` or `_unsetenv_r(_REENT, ...)` and return the reentrant result.

## Dependencies
Includes `<stddef.h>`, `<stdlib.h>`, and `<string.h>`. Declares `_unsetenv_r`; `_setenv_r` is expected from standard headers or the companion implementation.

## Integration Points
Connects standard libc environment mutation APIs to `setenv_r.c`, which owns locking, validation, allocation, and `environ` modification.

## Risks
No logic is local, so all error and allocation behavior is inherited. `_REENT_ONLY` builds omit these public symbols.

## Test/Build Signals
Build should verify public wrappers are present only when allowed. Runtime tests should cover setting, overwriting, non-overwriting, invalid names, and unsetting repeated entries.
