# Research: sources/uclibc-ng/libc/misc/time/ftime.c

## Purpose

`ftime.c` implements the legacy SUSv3 `ftime` API, filling a `struct timeb` with current time and timezone information.

## Important APIs and Data Structures

Important API is `int ftime(struct timeb *timebuf). Important data structures are struct timeval tv`, `struct timezone tz`, `and output fields time`, `millitm`, `timezone`, `and dstflag`.

## Control Flow

The function calls `gettimeofday(&tv, &tz)`, copies seconds to `timebuf->time`, rounds microseconds up to milliseconds with `(tv.tv_usec + 999) / 1000`, and copies timezone minutes-west and daylight-saving flag from `struct timezone`.

## Dependencies

It depends on `<sys/timeb.h>`, `<sys/time.h>`, `and gettimeofday. Its build is feature-gated by UCLIBC_SUSV3_LEGACY in Makefile.in`.

## Integration Points

The file integrates legacy applications using `ftime` with the libc time subsystem while keeping the API optional for smaller builds.

## Risks

The API is obsolete, and timezone data from `gettimeofday` is historically weak on Linux. The millisecond calculation can produce `1000` when `tv_usec` is near one second because it rounds up without carrying into `time`.

## Test/Build Signals

Build signals are object presence only when legacy support is enabled. Tests should verify sane field population and behavior around subsecond rounding.
