# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygerrno.h

## Purpose

`cygerrno.h` declares and defines Cygwin internal helpers for mapping Windows, NT, and Winsock errors to POSIX `errno` and for preserving errno across scoped operations.

## Important APIs/Data Structures

- Mapping APIs: `seterrno_from_win_error()`, `seterrno_from_nt_status()`, `geterrno_from_win_error()`, and `geterrno_from_nt_status()`.
- Convenience macros: `__seterrno()`, `__seterrno_from_win_error()`, `__seterrno_from_nt_status()`, `set_errno()`, `set_winsock_errno()`, and `get_errno()`.
- `__set_errno()` updates both `errno` and `_REENT_ERRNO(_impure_ptr)`.
- `save_errno` is an RAII helper that restores errno in its destructor.

## Control Flow

Callers use mapping helpers to translate the current `GetLastError()`, an explicit Windows error, an NTSTATUS, or a Winsock error into POSIX errno. `set_errno()` logs the assignment with function and line information. `save_errno` captures errno on construction, optionally sets a temporary value, and restores the saved value at scope exit unless reset.

## Dependencies

The header depends on `<errno.h>`, Windows `DWORD`, `GetLastError()`, `NTSTATUS`, Cygwin debug logging, and Newlib reentrancy state through `_impure_ptr`.

## Integration Points

This header is used across Cygwin syscall wrappers and runtime code whenever Windows errors cross the POSIX API boundary. It keeps plain `errno` and Newlib's reentrant errno synchronized.

## Risks

Incorrect mappings change user-visible POSIX behavior. The default error value is hard-coded as numeric `13` for `EACCES`, so readability depends on the comment. `save_errno` restores errno unconditionally, which is useful but can hide deliberate inner error changes if used too broadly.

## Test/Build Signals

Tests should cover representative Windows, NTSTATUS, and Winsock mappings, synchronization of `errno` and `_REENT_ERRNO`, scoped restoration through `save_errno`, and macro call sites preserving file/function/line debug metadata.
