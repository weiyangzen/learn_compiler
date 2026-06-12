# Research: sources/newlib-cygwin/newlib/libc/stdlib/getenv.c

## Purpose

`getenv.c` provides the non-reentrant public environment lookup wrappers when `_REENT_ONLY` is not defined.

## Important APIs/Data Structures

- `_findenv(const char *name, int *offset)` returns the value pointer and reports the environment-array index.
- `getenv(const char *name)` returns the value pointer for `name` or `NULL`.
- `_REENT` identifies the current reentrancy object used to call `_findenv_r`.

## Control Flow

Both functions are thin wrappers. `_findenv()` forwards its arguments to `_findenv_r(_REENT, ...)`; `getenv()` creates a local offset and forwards to `_findenv_r()`.

## Dependencies

`stdlib.h`, `stddef.h`, and `string.h` provide declarations used by the environment API. The implementation depends on `_findenv_r()` from `getenv_r.c` and on the process `environ` array through that reentrant helper.

## Integration Points

`setenv`, `unsetenv`, and public libc callers rely on `_findenv()`/`getenv()` to locate entries consistently with the reentrant implementation. `_REENT_ONLY` removes these global wrappers for configurations that expose only reentrant APIs.

## Risks

- The returned pointer aliases the live environment storage and becomes stale after environment mutation.
- Thread-safety depends on the locking in `_findenv_r()` and callers avoiding concurrent mutation without the same discipline.
- Invalid names containing `=` are normalized by the reentrant helper, not by this wrapper.

## Test/Build Signals

Tests should verify found, missing, empty-value, and `name=value` input cases, plus builds with `_REENT_ONLY` enabled and disabled.
