# Research: sources/newlib-cygwin/newlib/libc/stdio/tmpnam.c

## Purpose

`tmpnam.c` implements `tmpnam()`, `tempnam()`, and their reentrant variants. It generates candidate temporary pathnames using a directory, prefix, process id, and per-reentrancy increment counter, while checking that the path does not already exist.

## Important APIs and Data Structures

- `_tmpnam_r(struct _reent *, char *)` writes into caller storage or the reentrancy emergency buffer.
- `_tempnam_r(struct _reent *, const char *, const char *)` allocates a result string with `_malloc_r()`.
- `worker()` formats and probes candidate names.
- `_REENT_INC(p)` supplies the per-reent sequence component; `_REENT_EMERGENCY(p)` supplies fallback static storage.
- `_tls_inc` and `_tls_emergency` are declared for `_REENT_THREAD_LOCAL` builds.

## Control Flow

`worker()` formats `%s/%s%x.%x`, increments the sequence value, and attempts `_open_r(..., O_RDONLY)`. If the open succeeds, the file exists, so it closes the descriptor and tries another name. If open fails with `ENOSYS`, it clears the result and reports failure; otherwise it treats the missing file as an available name. `_tmpnam_r()` chooses either caller storage or the emergency buffer, uses `_getpid_r()` as one name component, then calls `worker()`. `_tempnam_r()` chooses `dir`, then `TMPDIR`, then `P_tmpdir`; computes a conservative allocation size; and uses pid xor reent pointer as another discriminator.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdlib.h`, `string.h`, `fcntl.h`, and `errno.h`. It calls `_sprintf_r`, `_open_r`, `_close_r`, `_getpid_r`, `_malloc_r`, and `getenv`.

## Integration Points

`tmpfile.c` consumes `_tmpnam_r()` and relies on its collision avoidance loop. Public `tmpnam()` and `tempnam()` are thin `_REENT` wrappers unless `_REENT_ONLY` is enabled.

## Risks

The returned name is only a name; callers must still create it safely. `_tempnam_r()` leaks `filename` if allocation succeeds but `worker()` fails, because it returns `NULL` without freeing. The existence probe is not atomic with later creation, so direct callers need exclusive open semantics. The emergency buffer path is shared per reentrancy context and is overwritten by later calls.

## Test and Build Signals

Build signals include `_REENT_THREAD_LOCAL` and `_REENT_ONLY` variants. Runtime signals include unique-looking names across repeated calls, correct fallback from `dir` to `TMPDIR` to `P_tmpdir`, `NULL` on `ENOSYS`, and correct interaction with `_tmpfile_r()` retrying collisions.
