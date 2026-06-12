# Research: sources/newlib-cygwin/newlib/libc/stdlib/putenv_r.c

## Purpose
Implements the reentrant `putenv` worker that parses a `name=value` string and updates the process environment.

## Important APIs/Data Structures
Exports `_putenv_r(struct _reent *, char *)`. It duplicates the input with `_strdup_r`, splits at the first `=`, calls `_setenv_r`, and frees the temporary copy.

## Control Flow
The function duplicates `str`; failure returns `1`. If no `=` is present, it frees the copy and returns `1`. Otherwise it temporarily terminates the name, calls `_setenv_r(..., rewrite=1)`, frees, and returns `_setenv_r`'s status.

## Dependencies
Uses `<reent.h>`, `<stdlib.h>`, `<string.h>`, `_strdup_r`, `_free_r`, and `_setenv_r`.

## Integration Points
Feeds environment changes into `setenv_r.c`, which owns locking and `environ` resizing.

## Risks
This implementation copies the string, so later caller modifications do not alter the environment. It returns `1` for parse/allocation failures rather than consistently setting `errno` itself.

## Test/Build Signals
Tests should verify malformed input, allocation failure paths, overwrite behavior, and that freeing or changing the original string after `putenv` does not corrupt `environ`.
