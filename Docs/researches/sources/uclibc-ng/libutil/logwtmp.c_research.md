# Research: sources/uclibc-ng/libutil/logwtmp.c

## Purpose
Implements `logwtmp()`, appending a login or logout record to the wtmp history file.

## Important APIs/Data Structures
- Public API: `void logwtmp(const char *line, const char *name, const char *host)`.
- Uses `struct UT`, `_PATH_WTMP`, and `updwtmp()`.

## Control Flow
Zeroes a utmp record, sets type to `USER_PROCESS` when `name` is non-empty or `DEAD_PROCESS` otherwise, records pid, line, name, host, and current timestamp, then appends the record to wtmp.

## Dependencies
Depends on `internal/utmp.h`, getpid, gettimeofday/time64 compatibility, and string APIs.

## Integration Points
Built with utmp/utmpx support and used by session management tools to record audit history.

## Risks
The code unconditionally writes `ut_type`, `ut_pid`, and `ut_host` fields through `struct UT`; compatibility depends on `internal/utmp.h` normalizing field availability. Long fields are truncated. No error is reported to callers.

## Test/Build Signals
Tests should validate USER_PROCESS vs DEAD_PROCESS selection and appended wtmp contents using a test wtmp path or mocked `updwtmp()`.
