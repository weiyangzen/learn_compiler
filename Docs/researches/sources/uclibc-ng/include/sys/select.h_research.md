# Research: sources/uclibc-ng/include/sys/select.h

## Purpose

`sources/uclibc-ng/include/sys/select.h defines fd_set`, `fd manipulation macros`, `select`, `and pselect` declarations for descriptor readiness multiplexing. In this subset it should be read as part of the fd-set multiplexing API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SELECT_H 1`
- `#define __need_time_t`
- `#define __need_timespec`
- `#define __need_timeval`
- `#define __NFDBITS (8 * sizeof (__fd_mask))`
- `#define __FDELT(d) ((d) / __NFDBITS)`
- `#define __FDMASK(d) ((__fd_mask) 1 << ((d) % __NFDBITS))`
- `#define FD_SETSIZE __FD_SETSIZE`

Important type declarations include:
- `typedef __sigset_t sigset_t;`
- `typedef __suseconds_t suseconds_t;`
- `typedef long int __fd_mask;`
- `typedef struct`
- `typedef __fd_mask fd_mask;`
- `struct timeval *__restrict __timeout);`

Exported or inline callable declarations include:
- `extern int select (int __nfds, fd_set *__restrict __readfds, fd_set *__restrict __writefds, fd_set *__restrict __exceptfds, struct timeval *__restrict __timeout);`
- `extern __typeof(select) __select_nocancel attribute_hidden;`
- `extern int pselect (int __nfds, fd_set *__restrict __readfds, fd_set *__restrict __writefds, fd_set *__restrict __exceptfds, const struct timespec *__restrict __timeout, const __si`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SELECT_H`, `__need_time_t`, `__need_timespec)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_MISC`, `__USE_XOPEN` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/types.h>`, `#include <bits/select.h>`, `#include <bits/sigset.h>`, `#include <time.h>`, `#include <bits/time.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It is used directly by event loops and indirectly by `sys/time.h`. It depends on `bits/select.h`, signal set definitions, and timeval/timespec types.

## Risks

`FD_SETSIZE`, `__fd_mask`, and macro-based fd operations must remain consistent across architectures. Mis-sized fd sets can cause memory corruption in callers, and duplicate timeval declarations are a common header-order problem.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/select.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
