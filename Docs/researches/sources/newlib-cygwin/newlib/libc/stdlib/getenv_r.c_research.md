# Research: sources/newlib-cygwin/newlib/libc/stdlib/getenv_r.c

## Purpose

`getenv_r.c` implements the reentrant environment lookup core used by both public and `_r` environment APIs.

## Important APIs/Data Structures

- `_findenv_r(struct _reent *reent_ptr, const char *name, int *offset)` scans `environ` and returns the value pointer.
- `_getenv_r(struct _reent *reent_ptr, const char *name)` is the reentrant `getenv` wrapper.
- `ENV_LOCK` and `ENV_UNLOCK` guard access to the environment vector.

## Control Flow

`_findenv_r()` computes the length of the variable name up to `=` or NUL, locks the environment, scans each `name=value` entry, and returns a pointer just past the matching `=` while setting `*offset`. It unlocks on both found and not-found paths. `_getenv_r()` only allocates a local offset and delegates.

## Dependencies

`envlock.h` supplies the environment lock macros. The file uses `stdlib.h`, `stddef.h`, and `string.h`, and it depends on the global `environ` storage defined elsewhere in libc/startup integration.

## Integration Points

`getenv.c`, set/unset environment routines, and reentrant libc users share this lookup path so offset semantics remain consistent across environment operations.

## Risks

- Returned pointers are protected only during lookup; later mutations can invalidate them.
- The function tolerates names containing `=` by truncating at the first `=`, matching historic behavior but surprising strict callers.
- If `environ` is replaced externally without using the same lock, this code cannot provide full thread safety.

## Test/Build Signals

Coverage should include concurrent lookup/mutation stress with the environment lock, entries with common prefixes, empty values, missing `environ`, names containing `=`, and offset use by mutation callers.
