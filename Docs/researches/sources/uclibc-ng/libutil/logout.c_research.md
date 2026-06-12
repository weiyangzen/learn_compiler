# Research: sources/uclibc-ng/libutil/logout.c

## Purpose
Implements `logout()`, marking a utmp entry for a terminal line as logged out/dead.

## Important APIs/Data Structures
- Public API: `int logout(const char *line)`.
- Uses internal `struct UT`, `getutline()`, `pututline()`, `setutent()`, and `endutent()`.
- Clears `ut_name`, optionally `ut_host`, updates timestamp, and optionally sets `ut_type = DEAD_PROCESS`.

## Control Flow
Builds a search record for a `USER_PROCESS` on the requested line, opens utmp iteration, finds the matching entry, clears user/host data, timestamps it with `gettimeofday()` or `time()`, marks it dead, writes it back, closes utmp, and returns 1 if updated.

## Dependencies
Depends on `internal/utmp.h`, string/time APIs, and time64 compatibility macros.

## Integration Points
Built only with utmp/utmpx support and complements `login()` and `logwtmp()`.

## Risks
`strncpy(tmp.ut_line, line, sizeof tmp.ut_line)` may omit a null terminator if `line` is too long, depending on utmp lookup expectations. It preserves caller-selected utmp files instead of forcing `_PATH_UTMP`. No wtmp entry is written here; callers may need `logwtmp()` separately.

## Test/Build Signals
Tests should create a utmp record, call `logout(line)`, and confirm cleared fields, timestamp update, dead type, and return values for present/missing lines.
