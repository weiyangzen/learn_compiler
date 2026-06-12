# Research: sources/uclibc-ng/include/sys/sysmacros.h

## Purpose

`sources/uclibc-ng/include/sys/sysmacros.h declares or defines major`, `minor`, `and makedev` helpers. In this subset it should be read as part of the device number macros surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SYSMACROS_H 1`

Exported or inline callable declarations include:
- `extern unsigned int gnu_dev_major (unsigned long long int __dev) __THROW __attribute__ ((__const__));`
- `extern unsigned int gnu_dev_minor (unsigned long long int __dev) __THROW __attribute__ ((__const__));`
- `extern unsigned long long int gnu_dev_makedev (unsigned int __major, unsigned int __minor) __THROW __attribute__ ((__const__));`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SYSMACROS_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_EXTERN_INLINES` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

Filesystem and device-management code uses it to decompose and compose `dev_t` values.

## Risks

Device number bit layout is ABI-sensitive and differs historically across libc implementations.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/sysmacros.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
