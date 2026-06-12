# Research: sources/newlib-cygwin/newlib/libc/stdlib/setenv_r.c

## Purpose
Implements reentrant environment mutation for `setenv`, `unsetenv`, and `putenv`.

## Important APIs/Data Structures
Exports `_setenv_r(struct _reent *, const char *, const char *, int)` and `_unsetenv_r(struct _reent *, const char *)`. Uses `extern char **environ`, a local `char ***p_environ`, static `alloced`, and `_findenv_r`.

## Control Flow
`_setenv_r` rejects names containing `=`, locks `ENV_LOCK`, finds an existing entry, optionally rewrites in place, or grows/copies `environ`, allocates `name=value`, stores it, unlocks, and returns. `_unsetenv_r` validates the name, locks, repeatedly finds matching entries, shifts later pointers left, then unlocks.

## Dependencies
Uses `<reent.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `envlock.h`, `_malloc_r`, `_realloc_r`, and `_findenv_r`.

## Integration Points
Backs public `setenv`, `unsetenv`, and `_putenv_r`. The pointer-to-`environ` indirection is meant to tolerate user-declared `environ` in shared/small-data systems.

## Risks
Allocated replacement strings are not freed when overwritten or unset in this file, matching simple historical environment handling but leaking environment storage. Static `alloced` assumes ownership after first growth.

## Test/Build Signals
Tests should cover invalid names, rewrite false, in-place shorter replacement, growth from initial environment, duplicate removal, and lock-enabled builds.
