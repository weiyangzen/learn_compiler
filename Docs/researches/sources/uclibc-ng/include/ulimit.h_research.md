# Research: sources/uclibc-ng/include/ulimit.h

## Purpose

`sources/uclibc-ng/include/ulimit.h` defines ulimit commands and declares variadic `ulimit`. In this subset it should be read as part of the legacy ulimit API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _ULIMIT_H 1`
- `#define UL_GETFSIZE UL_GETFSIZE`
- `#define UL_SETFSIZE UL_SETFSIZE`

Important type declarations include:
- `enum`

Exported or inline callable declarations include:
- `extern long int ulimit (int __cmd, ...) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_ULIMIT_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

Old applications use it for file size limit queries/updates, though rlimit APIs are preferred.

## Risks

The interface is obsolete and variadic; command constants must map correctly to libc behavior.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<ulimit.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
