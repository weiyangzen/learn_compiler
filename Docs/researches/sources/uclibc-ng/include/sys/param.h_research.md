# Research: sources/uclibc-ng/include/sys/param.h

## Purpose

`sources/uclibc-ng/include/sys/param.h` collects compatibility constants such as path limits, bit/byte helpers, and min/max macros. In this subset it should be read as part of the BSD system parameter macros surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_PARAM_H 1`
- `#define NBBY CHAR_BIT`
- `#define MAXSYMLINKS 20`
- `#define CANBSIZ MAX_CANON`
- `#define MAXPATHLEN PATH_MAX`
- `#define NOFILE 256`
- `#define NCARGS 131072`
- `#define setbit(a,i) ((a)[(i)/NBBY] |= 1<<((i)%NBBY))`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_PARAM_H`), preventing duplicate declarations in large include graphs. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

Direct dependencies are: `#include <limits.h>`, `#include <linux/limits.h>`, `#include <linux/param.h>`, `#include <sys/types.h>. Use of linux/...` headers ties the exposed constants or structs to kernel UAPI headers.

## Integration Points

Legacy code includes it for historical BSD constants not provided by narrower POSIX headers.

## Risks

It can collide with application `MIN`/`MAX` macros and depends on Linux limit headers.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/param.h>` under the target uClibc-ng configuration; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
