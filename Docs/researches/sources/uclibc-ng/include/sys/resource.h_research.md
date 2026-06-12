# Research: sources/uclibc-ng/include/sys/resource.h

## Purpose

`sources/uclibc-ng/include/sys/resource.h exposes getrlimit`, `setrlimit`, `getrusage`, priority controls, and related resource limit enums/types. In this subset it should be read as part of the resource limits and priority API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_RESOURCE_H 1`

Important type declarations include:
- `typedef __id_t id_t;`
- `typedef enum __rlimit_resource __rlimit_resource_t;`
- `typedef enum __rusage_who __rusage_who_t;`
- `typedef enum __priority_which __priority_which_t;`
- `typedef int __rlimit_resource_t;`
- `typedef int __rusage_who_t;`
- `typedef int __priority_which_t;`
- `struct rlimit *__rlimits) __THROW;`

Exported or inline callable declarations include:
- `extern int getrlimit (__rlimit_resource_t __resource, struct rlimit *__rlimits) __THROW;`
- `extern int __REDIRECT_NTH (getrlimit, (__rlimit_resource_t __resource, struct rlimit *__rlimits), getrlimit64);`
- `extern int getrlimit64 (__rlimit_resource_t __resource, struct rlimit64 *__rlimits) __THROW;`
- `extern int setrlimit (__rlimit_resource_t __resource, const struct rlimit *__rlimits) __THROW;`
- `extern int __REDIRECT_NTH (setrlimit, (__rlimit_resource_t __resource, const struct rlimit *__rlimits), setrlimit64);`
- `extern int setrlimit64 (__rlimit_resource_t __resource, const struct rlimit64 *__rlimits) __THROW;`
- `extern int getrusage (__rusage_who_t __who, struct rusage *__usage) __THROW;`
- `extern int getpriority (__priority_which_t __which, id_t __who) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_RESOURCE_H)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_LARGEFILE64` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/resource.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Schedulers, shells, test runners, and daemons use it for rlimits and accounting. It delegates platform constants and structures to `bits/resource.h` and libc syscall wrappers.

## Risks

Resource enum values and `rlim_t` widths are ABI contracts. Feature-test macros choose between enum and int typedef forms, so analyzers and bindings must handle both.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/resource.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
