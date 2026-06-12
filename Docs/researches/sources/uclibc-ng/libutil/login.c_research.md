# Research: sources/uclibc-ng/libutil/login.c

## Purpose
Implements `login()`, writing a user login record to utmp and wtmp using the caller-supplied utmp entry as a template.

## Important APIs/Data Structures
- Public API: `void login(const struct utmp *entry)`.
- Uses internal `struct UT` abstraction from `internal/utmp.h` for utmp/utmpx compatibility.
- Updates `ut_type`, `ut_pid`, `ut_line`, and then calls `pututline()` and `updwtmp()`.

## Control Flow
Copies the caller entry, fills process type and pid when fields exist, scans fds 0..2 with `ttyname_r()`, strips a leading `/dev/` into `ut_line`, writes matching `ut_id` records to utmp if a tty exists, otherwise sets `???`, then appends to wtmp.

## Dependencies
Depends on utmp internals, ttyname APIs, getpid, string routines, and `_PATH_WTMP`.

## Integration Points
Built only when utmp or utmpx support is enabled. Used by login/session tools and complements `logout()`/`logwtmp()`.

## Risks
The caller must set `ut_id`; this function does not. It does not force `utmpname(_PATH_UTMP)`, preserving caller-selected files but differing from some historical behavior. `strncpy` truncates long tty names. If no stdio fd is a tty, no utmp record is written but wtmp still is.

## Test/Build Signals
Tests need a controlled utmp/wtmp path or mock utmp backend. Cover tty and no-tty cases, `ut_id` replacement semantics, and field availability under utmp vs utmpx configurations.
