# Research: sources/uclibc-ng/include/sys/timeb.h

## Purpose

`sources/uclibc-ng/include/sys/timeb.h` defines `struct timeb` and declares `ftime`. In this subset it should be read as part of the legacy millisecond time API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_TIMEB_H 1`
- `#define __need_time_t`

Important type declarations include:
- `struct timeb`

Exported or inline callable declarations include:
- `extern int ftime (struct timeb *__timebuf);`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_TIMEB_H`, `__need_time_t`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <time.h>`.

## Integration Points

Old applications use it for wall-clock time with millisecond and timezone fields.

## Risks

The API is obsolete and less precise than modern clock APIs; timezone fields are legacy.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/timeb.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
