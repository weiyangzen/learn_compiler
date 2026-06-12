# Research: sources/uclibc-ng/include/sys/times.h

## Purpose

`sources/uclibc-ng/include/sys/times.h` defines `struct tms` and declares `times`. In this subset it should be read as part of the process CPU times API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_TIMES_H 1`
- `#define __need_clock_t`

Important type declarations include:
- `struct tms`

Exported or inline callable declarations include:
- `extern clock_t times (struct tms *__buffer) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_TIMES_H`, `__need_clock_t`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <time.h>`.

## Integration Points

Build systems and profiling tools use it for process/user/system tick accounting.

## Risks

Clock tick interpretation depends on `sysconf(_SC_CLK_TCK)` and kernel accounting semantics.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/times.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
