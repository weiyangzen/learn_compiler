# Research: sources/uclibc-ng/libc/misc/utmp/utent.c

## Purpose

`utent.c` implements the utmp/utmpx record iteration and update APIs over the configured utmp file. It provides one shared implementation with aliases for `getutent`/`getutxent` and related functions.

## Important APIs and Data Structures

Important APIs are `setutent`, `getutent`, `endutent`, `getutid`, `getutline`, `pututline`, `utmpname`, `updwtmp`, `and their utmpx aliases. Important state includes static_fd`, `static_utmp`, `current_file`, `default_file`, `and the utmplock mutex. The record type is struct UT from internal/utmp.h`.

## Control Flow

`set` opens the current utmp file read-write or read-only and rewinds existing descriptors. `get` lazily opens the file, allocates one static record buffer, and reads fixed-size records. `getid` scans for records matching either time/run-level types or process `ut_id`; `getline` scans for login/user records by `ut_line`; `putline` seeks to the matching record or appends; `name` switches files; `updw` appends to wtmp under `lockf`.

## Dependencies

Dependencies include `<paths.h>`, `<fcntl.h>`, `not-cancel syscall wrappers`, `internal/utmp.h`, `bits/uClibc_mutex.h`, malloc/free, string comparison, and fixed utmp record layout.

## Integration Points

It integrates libc's utmp and utmpx public APIs with the configured system accounting files. Aliasing through `other(...)` maps the same implementation to both naming families.

## Risks

Risks include global descriptor and record state, fixed-size record I/O with no partial-record recovery, static buffer lifetime, and write behavior that assumes a valid open descriptor. The comments highlight standard ambiguity, so compatibility differences across systems are likely.

## Test and Build Signals

Build signals are gated by `UCLIBC_HAS_UTMP` or `UCLIBC_HAS_UTMPX`. Test signals should include read-only and read-write utmp files, matching by `ut_id` and `ut_line`, append versus replace in `pututline`, file switching with `utmpname`, and wtmp append locking.
