# Research: sources/uclibc-ng/include/sys/timex.h

## Purpose

`sources/uclibc-ng/include/sys/timex.h declares NTP/time adjustment constants`, `struct timex`, `struct ntptimeval`, and adjustment function prototypes. In this subset it should be read as part of the kernel clock discipline API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_TIMEX_H 1`
- `#define ADJ_OFFSET 0x0001 /* time offset */`
- `#define ADJ_FREQUENCY 0x0002 /* frequency offset */`
- `#define ADJ_MAXERROR 0x0004 /* maximum time error */`
- `#define ADJ_ESTERROR 0x0008 /* estimated time error */`
- `#define ADJ_STATUS 0x0010 /* clock status */`
- `#define ADJ_TIMECONST 0x0020 /* pll time constant */`
- `#define ADJ_TAI 0x0080 /* set TAI offset */`

Important type declarations include:
- `struct ntptimeval`
- `struct timeval time; /* current time (ro) */`
- `struct timex`
- `struct timeval time; /* (read only) */`
- `struct timeval time; /* (read only) */`

Exported or inline callable declarations include:
- `extern int __adjtimex (struct timex *__ntx) __THROW;`
- `extern int adjtimex (struct timex *__ntx) __THROW;`
- `extern int ntp_gettime (struct ntptimeval *__ntv) __THROW;`
- `extern int ntp_adjtime (struct timex *__tntx) __THROW;`
- `extern int clock_adjtime (clockid_t __clock_id, struct timex *__ntx) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_TIMEX_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/time.h>`, `#include <time.h>`.

## Integration Points

Time synchronization tools use it with `adjtimex`, `ntp_adjtime`, `and clock_adjtime. It integrates with sys/time.h`, `time.h`, and kernel-compatible time discipline data.

## Risks

This API is tightly coupled to kernel struct layout and feature availability. Incorrect field types or status constants can break NTP daemons and clock-control utilities.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/timex.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
