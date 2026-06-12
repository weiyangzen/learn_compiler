# Research: sources/uclibc-ng/include/time.h

## Purpose

`sources/uclibc-ng/include/time.h` declares the core time types, calendar structures, formatting/parsing APIs, timers, sleep calls, and timezone globals exposed by uClibc-ng. In this subset it should be read as part of the ISO/POSIX time interfaces surface, not as an implementation file.

## Important APIs and Data Structures

Important type declarations include:
- `typedef __clock_t clock_t;`
- `typedef __time_t time_t;`
- `typedef __clockid_t clockid_t;`
- `typedef __timer_t timer_t;`
- `struct timespec`
- `struct tm`
- `struct itimerspec`
- `struct timespec it_interval;`

Exported or inline callable declarations include:
- `extern clock_t clock (void) __THROW;`
- `extern time_t time (time_t *__timer) __THROW;`
- `extern double difftime (time_t __time1, time_t __time0) __THROW __attribute__ ((__const__));`
- `extern time_t mktime (struct tm *__tp) __THROW;`
- `extern size_t strftime (char *__restrict __s, size_t __maxsize, const char *__restrict __format, const struct tm *__restrict __tp) __THROW;`
- `extern char *strptime (const char *__restrict __s, const char *__restrict __fmt, struct tm *__tp) __THROW;`
- `extern size_t strftime_l (char *__restrict __s, size_t __maxsize, const char *__restrict __format, const struct tm *__restrict __tp, __locale_t __loc) __THROW;`
- `extern char *strptime_l (const char *__restrict __s, const char *__restrict __fmt, struct tm *__tp, __locale_t __loc) __THROW;`

## Control Flow

The control flow is intentionally shallow: inclusion immediately delegates to another header or exposes constants without local branching. Feature-test branches such as `__USE_GNU`, `__USE_BSD`, `__USE_MISC`, `__USE_XOPEN`, `__USE_POSIX` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

The header has no direct `#include` directives; it is macro/constant-only or relies on the including context for prerequisite names.

## Integration Points

It is a central public header used by POSIX applications and by other libc headers such as `sys/time.h`, `sys/times.h`, `and System V IPC headers. It integrates with bits/time.h`, `bits/types.h`, feature-test macros, and libc implementations of clock and timer syscalls.

## Risks

Time headers are ABI-sensitive because `time_t`, `clock_t`, `struct tm`, `struct timespec`, and feature-gated prototypes differ by architecture and large-time configuration. Parser or build changes can expose duplicate typedefs or hide POSIX functions.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<time.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
