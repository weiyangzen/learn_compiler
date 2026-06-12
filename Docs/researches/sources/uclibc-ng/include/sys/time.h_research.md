# Research: sources/uclibc-ng/include/sys/time.h

## Purpose

`sources/uclibc-ng/include/sys/time.h` declares `timeval`, timezone, get/set time, interval timers, and timeval utility functions. In this subset it should be read as part of the timeofday and interval timer API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_TIME_H 1`
- `#define __need_time_t`
- `#define __need_timeval`
- `#define ITIMER_REAL ITIMER_REAL`
- `#define ITIMER_VIRTUAL ITIMER_VIRTUAL`
- `#define ITIMER_PROF ITIMER_PROF`

Important type declarations include:
- `typedef __suseconds_t suseconds_t;`
- `struct timezone`
- `typedef struct timezone *__restrict __timezone_ptr_t;`
- `typedef void *__restrict __timezone_ptr_t;`
- `struct timeval *__olddelta) __THROW;`
- `enum __itimer_which`
- `struct itimerval`
- `struct timeval it_interval;`

Exported or inline callable declarations include:
- `extern int gettimeofday (struct timeval *__restrict __tv, __timezone_ptr_t __tz) __THROW __nonnull ((1));`
- `extern int settimeofday (const struct timeval *__tv, const struct timezone *__tz) __THROW;`
- `extern int adjtime (const struct timeval *__delta, struct timeval *__olddelta) __THROW;`
- `extern int getitimer (__itimer_which_t __which, struct itimerval *__value) __THROW;`
- `extern int setitimer (__itimer_which_t __which, const struct itimerval *__restrict __new, struct itimerval *__restrict __old) __THROW;`
- `extern int utimes (const char *__file, const struct timeval __tvp[2]) __THROW __nonnull ((1));`
- `extern int lutimes (const char *__file, const struct timeval __tvp[2]) __THROW __nonnull ((1));`
- `extern int futimes (int __fd, const struct timeval __tvp[2]) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_TIME_H`, `__need_time_t`, `__need_timeval)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_BSD` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/types.h>`, `#include <time.h>`, `#include <bits/time.h>`, `#include <sys/select.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It is used by timing code and by `select` users needing `struct timeval`.

## Risks

Header-order interactions with `<time.h>` and `sys/select.h` can produce duplicate or missing time structures.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/time.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
