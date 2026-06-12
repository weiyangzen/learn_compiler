# Research: sources/newlib-cygwin/winsup/cygwin/tzcode/localtime_wrapper.c

## Purpose
This file adapts NetBSD tzcode for Cygwin. It defines Cygwin-specific locking and configuration macros, synthesizes a POSIX TZ string from Windows `TIME_ZONE_INFORMATION`, includes the patched localtime implementation, and exposes helper functions for Cygwin's extended `struct tm` timezone members.

## Important APIs/data structures
- `tzset_guard` is a process-local `SRWLOCK` used through `rwlock_wrlock` and `rwlock_unlock` macros expected by the included tzcode.
- `tzgetwintzi(char *wildabbr, char *outbuf)` builds a TZ string from Windows standard/daylight names, biases, and transition dates.
- Included implementation: `private.h`, `tzfile.h`, and `localtime.patched.c`.
- Cygwin helpers are `__cygwin_gettzoffset`, `__cygwin_gettzname`, and the alias `tzset_unlocked` to `_tzset_unlocked`.

## Control flow
- The file sets feature macros (`lint`, `HAVE_POSIX_DECLS 0`, `USG_COMPAT 1`, `NO_ERROR_IN_DST_GAP`, `state __state`) before including tzcode headers.
- `tzgetwintzi` calls `GetTimeZoneInformation`, extracts uppercase ASCII abbreviation letters from Windows wide names, falls back to `wildabbr` if too short, appends standard and daylight offsets, and emits `Mmonth.week.weekday/hour[:minute[:second]]` rules if a daylight date exists.
- The patched localtime body uses these macros and Cygwin-specific additions; after inclusion this file defines helpers that read `tm_gmtoff`/`tm_zone` when the running Cygwin version supports extra `struct tm` members, otherwise falls back to newlib `__tzinfo` and `_tzname`.

## Dependencies
- Depends on Cygwin headers `winsup.h`, `perprocess.h`, `cygwin/version.h`, and `<sys/_tz_structs.h>`.
- Depends on embedded `tz_posixrules.h` and the patched implementation file `localtime.patched.c`.
- Uses Win32 `GetTimeZoneInformation`, `TIME_ZONE_INFORMATION`, and SRW lock APIs.
- Uses C library helpers such as `div`, `strcpy`, `strlen`, `strchr`, and `abs`.

## Integration points
- This wrapper is likely the actual Cygwin build unit for the tzcode implementation rather than compiling `localtime.c` directly.
- `tzgetwintzi` is the bridge from Windows Control Panel timezone data to POSIX TZ syntax when no Unix-style zone file/env setting is available.
- `__cygwin_gettzoffset` and `__cygwin_gettzname` provide ABI-compatible access for code that needs timezone information from `struct tm` or legacy globals.

## Risks
- Abbreviation extraction only accepts uppercase ASCII letters; non-English Windows names often fall back to wildcard abbreviations.
- The code builds into caller-provided `outbuf` without explicit local size checks in this wrapper; safety depends on the buffer contract in the included tzcode.
- Offset sign conventions differ between Windows bias and POSIX TZ strings; regressions here invert timezones.
- Inclusion of `localtime.patched.c` means macro order is critical, and drift between NetBSD source, patched copy, and wrapper macros can silently change ABI behavior.

## Test/build signals
- Build should verify that `localtime.patched.c` sees these macros before defining state, locks, and exported symbols.
- Tests should cover Windows timezone fallback for English and non-English names, standard-only zones, zones with daylight transitions including minute/second fields, Cygwin version gating for `tm_gmtoff`/`tm_zone`, and `_tzset_unlocked` alias availability.
