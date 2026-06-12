# Research: sources/newlib-cygwin/winsup/cygwin/tzcode/localtime.c

## Purpose
This file is NetBSD/tzdb local time conversion code adapted for Cygwin. It loads TZif zone files, parses POSIX `TZ` strings, computes local and UTC broken-down time, implements `mktime`-style reverse conversion, tracks timezone globals, and supports leap-second/POSIX timestamp conversion helpers.

## Important APIs/data structures
- Public functions include `tzset`, `tzsetwall`, `tzset_unlocked`, `tzalloc`, `tzfree`, `localtime`, `localtime_r`, `localtime_rz`, `gmtime`, `gmtime_r`, `offtime`, `offtime_r`, `ctime`, `ctime_r`, `ctime_rz`, `mktime`, `mktime_z`, `timelocal`, `timelocal_z`, `timegm`, `timeoff`, `time2posix`, `time2posix_z`, `posix2time`, and `posix2time_z`.
- Main data structures are `struct state`, `struct ttinfo`, `struct lsinfo`, and `struct rule`.
- Global state includes `__lclptr`, `gmtptr`, `lcl_TZname`, `lcl_is_set`, static `tm`, and compatibility globals `tzname`, `timezone`, `daylight`, and optional `altzone`.
- Parsing/loader helpers include `detzcode`, `detzcode64`, `tzloadbody`, `tzload`, `tzparse`, `transtime`, `getzname`, `getqzname`, `getnum`, `getsecs`, `getoffset`, and `getrule`.

## Control flow
- `tzset` locks `__lcl_lock`, calls `tzset_unlocked`, and loads the current `TZ` environment value through `tzsetlcl`.
- `tzsetlcl` caches the last TZ name, allocates `__lclptr` on demand, calls `zoneinit`, falls back to GMT-like empty-zone behavior on failure, updates timezone names, and records whether local time is set.
- `zoneinit` handles the fast empty-TZ case, otherwise tries `tzload` with extended data, then parses the name as a POSIX TZ string if file loading fails.
- `tzloadbody` resolves names under `TZDIR`, rejects invalid traversal/oversized inputs, reads a TZif buffer, decodes 32-bit and 64-bit sections, validates counts and leap seconds, builds transition/type/abbreviation arrays, merges trailing POSIX extension rules, detects repeating history/future cycles, and infers a default type.
- `tzparse` reads POSIX standard/DST names, offsets, and optional transition rules; it can load `TZDEFRULES` for default DST transitions or synthesize recurring transitions over a 400-year Gregorian cycle.
- `localsub` finds the applicable transition type for a `time_t`, handles repeat-cycle extrapolation, calls `timesub`, sets `tm_isdst`, `tm_zone`, and optionally updates `tzname`/`timezone` globals.
- `timesub` converts seconds since epoch to calendar fields, applying offset and leap-second correction with overflow checks.
- Reverse conversion (`mktime`, `timegm`, `timeoff`) uses `time1`/`time2`/`time2sub`, a binary search over `time_t`, DST-type adjustment, leap-second handling, and normalization of out-of-range `struct tm` fields.

## Dependencies
- Includes `namespace.h`, `private.h`, and `tzfile.h`; relies on constants such as `TZDIR`, `TZDEFAULT`, `TZDEFRULES`, `TZ_MAX_TIMES`, `SECSPERDAY`, and `TIME_T_MIN/MAX`.
- Uses POSIX file APIs `access`, `open`, `read`, `close`, memory allocation, environment access, and C string helpers.
- Locking macros `rwlock_wrlock` and `rwlock_unlock` are supplied by the integration wrapper in Cygwin builds.

## Integration points
- `localtime_wrapper.c` includes a patched copy of this file for Cygwin and supplies wrapper macros, locking, Windows fallback TZ synthesis, and exported Cygwin helpers.
- `times.cc` and other libc code consume `tzset`, `_timezone`, `_daylight`, `localtime`, `gmtime`, and `mktime`.
- Zone file compatibility depends on `tzfile.h` and installed `/usr/share/zoneinfo`, `/etc/localtime`, plus Cygwin's embedded `posixrules` fallback in the wrapper build.

## Risks
- The file is dense time arithmetic with many overflow paths; changes to `time_t` width, signedness, or constants can break boundary dates.
- TZif parsing intentionally rejects malformed counts and leap sequences; compatibility with newer TZif extensions depends on current limits.
- Global state plus a static `struct tm` requires correct locking and reentrant API selection.
- DST gaps/folds, `tm_isdst` hints, leap seconds, and 400-year repeat extrapolation are all high-risk behavioral surfaces.
- Cygwin uses a patched included copy in the wrapper, so edits to this file may not affect the actual build unless patch regeneration is understood.

## Test/build signals
- Build should compile both standalone tzcode and Cygwin wrapper inclusion paths, including feature macros from `private.h`.
- Tests should cover TZif v1/v2/v3 loading, POSIX TZ strings with quoted names and rules, missing zone files, default `posixrules`, DST gaps/folds, far past/future repeat extrapolation, leap seconds, `mktime` normalization, `timegm`, `localtime_rz`, timezone globals, and invalid/oversized TZ names.
