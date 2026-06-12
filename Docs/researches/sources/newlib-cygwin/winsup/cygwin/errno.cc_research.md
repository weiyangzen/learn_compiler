# Research: sources/newlib-cygwin/winsup/cygwin/errno.cc

## Purpose

`errno.cc` defines Cygwin's errno string table, maps Windows and NT errors to POSIX errno values, overrides strerror variants for newlib/Cygwin behavior, and implements GNU-style `error`/`error_at_line` reporting helpers.

## Important APIs/Data Structures

- `_sys_errlist[]` maps errno numbers 0 through 143 to messages, with some intentionally null or empty entries.
- `_sys_nerr` exposes the number of known errno strings.
- `errmap.h` supplies the Windows error code to errno mapping table and `errmap_size`.
- Error translation functions: `geterrno_from_win_error`, `seterrno_from_win_error`, `geterrno_from_nt_status`, and `seterrno_from_nt_status`.
- String APIs: `_strerror_r`, `strerror`, `strerror_l`, GNU `strerror_r`, and XSI `__xpg_strerror_r`.
- Reporting APIs and globals: `error`, `error_at_line`, `error_message_count`, `error_one_per_line`, and `error_print_progname`.

## Control Flow

Windows error mapping checks whether the numeric code is in `errmap` and has a nonzero mapped errno. If not, it returns the caller-supplied default. NT status mapping first calls `RtlNtStatusToDosError`, updates `LastError` in the setter path, and then uses the same Windows mapping.

`strerror_worker` returns a direct table string for known, non-empty entries. `_strerror_r` wraps it and formats `Unknown error N` into a thread-local buffer when unknown, optionally reporting `EINVAL` through `errptr`. `strerror` and GNU `strerror_r` set errno if `_strerror_r` reported a lookup error; GNU `strerror_r` returns either the caller buffer or the static/thread-local string depending on size. `__xpg_strerror_r` follows the integer-returning XSI contract and reports `ERANGE` for too-small buffers.

`error` and `error_at_line` increment `error_message_count`, flush stdout, print program name or a custom hook, print the formatted message and optional errno text, then exit when `status` is nonzero. `error_at_line` suppresses repeats for the same file and line when `error_one_per_line` is enabled.

## Dependencies

- Newlib headers are included under temporary macro renames to avoid conflicts with this file's exported definitions.
- `_impure_ptr` and `_REENT_ERRNO` tie errno to newlib reentrancy state.
- `_my_tls.locals.strerror_r_buf` and `_my_tls.locals.strerror_buf` provide thread-local unknown-error buffers.
- `ntdll.h` provides `RtlNtStatusToDosError`.
- `program_invocation_name`, stderr/stdout, and process `exit` are used by GNU error helpers.

## Integration Points

- Low-level wrappers across this subset call `__seterrno`, `__seterrno_from_win_error`, or `__seterrno_from_nt_status`, which are backed by these mapping functions.
- `external.cc` exposes `CW_GET_ERRNO_FROM_WINERROR`, `CW_SETERRNO`, and `CW_STRERROR` through `cygwin_internal`.
- `dlfcn.cc` uses `strerror(get_errno())` for `dlerror` messages.
- Newlib `perror` and related functions use `_strerror_r` to avoid clobbering the public `strerror` buffer.

## Risks

- Unknown Windows errors default to caller-provided errno, frequently `EACCES`; this can hide more precise failure causes.
- `_sys_errlist` has null slots and empty retired entries, so direct users of the table must tolerate nulls.
- GNU `strerror_r` returns the internal string if the caller buffer is too small instead of returning an error; consumers must follow GNU semantics.
- `error_at_line` stores last file/line in static variables without locking, so duplicate suppression is process-global and not thread-specific.

## Test/Build Signals

- Build signals include `static_assert` that `_sys_errlist` size matches errno 143 plus one.
- Unit tests should cover known and unknown errno strings, GNU and XSI `strerror_r` behavior, too-small buffers, Windows error mapping default fallback, NT status mapping, `error_one_per_line` suppression, and status-triggered process exit in harnessed form.
