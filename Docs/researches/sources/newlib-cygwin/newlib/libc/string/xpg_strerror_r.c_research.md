# Research: sources/newlib-cygwin/newlib/libc/string/xpg_strerror_r.c

## Purpose
`__xpg_strerror_r` implements the POSIX/XPG integer-returning `strerror_r` behavior on top of newlib's internal reentrant `_strerror_r` helper.

## Important APIs/Data Structures
Exports `int __xpg_strerror_r(int errnum, char *buffer, size_t n)`. Important data are the caller buffer, its length, the internal `char *error` string, and `result`, which `_strerror_r` can set for error status.

## Control Flow
The function rejects `n == 0` with `ERANGE`, calls `_strerror_r(_REENT, errnum, 1, &result)`, checks whether the message fits, truncates with `memcpy` plus a final NUL and returns `ERANGE` if not, otherwise copies with `strcpy` and returns `result` or `EINVAL` when the helper produced an empty unknown-error result.

## Dependencies
Undefines `__STRICT_ANSI__` before including `<errno.h>` and `<string.h>`. It depends on `_REENT`, `_strerror_r`, `strlen`, `memcpy`, `strcpy`, and the newlib errno namespace.

## Integration Points
This is the POSIX-compatible variant used to distinguish XPG `strerror_r` from the GNU `char *` variant while sharing the same internal message-generation path.

## Risks
Boundary behavior around `n == 1`, truncation, and unknown error numbers must preserve POSIX return codes. Because it calls `strlen` before copying, the internal error string must be NUL-terminated.

## Test/Build Signals
Build signals are visible prototypes for `_strerror_r` and `_REENT` after relaxing strict ANSI. Tests should cover valid errnos, unknown errnos, `n == 0`, exact-fit messages, truncation, and buffer NUL termination.
