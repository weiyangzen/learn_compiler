# Research: sources/uclibc-ng/include/sys/wait.h

## Purpose

`sources/uclibc-ng/include/sys/wait.h` declares wait status macros, wait functions, id types, and wait option interfaces used for child process collection. In this subset it should be read as part of the process wait status API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_WAIT_H 1`

Important type declarations include:
- `typedef union`
- `union wait *__uptr;`
- `typedef enum`
- `typedef __id_t id_t;`
- `struct rusage;`
- `struct rusage * __usage) __THROWNL;`
- `struct rusage *__usage) __THROWNL;`

Exported or inline callable declarations include:
- `extern __pid_t wait (__WAIT_STATUS __stat_loc);`
- `extern __pid_t waitpid (__pid_t __pid, int *__stat_loc, int __options);`
- `extern __typeof(waitpid) __waitpid_nocancel attribute_hidden;`
- `extern int waitid (idtype_t __idtype, __id_t __id, siginfo_t *__infop, int __options);`
- `extern __pid_t wait3 (__WAIT_STATUS __stat_loc, int __options, struct rusage * __usage) __THROWNL;`
- `extern __pid_t wait4 (__pid_t __pid, __WAIT_STATUS __stat_loc, int __options, struct rusage *__usage) __THROWNL;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_WAIT_H)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_BSD`, `__USE_XOPEN` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <signal.h>`.

## Integration Points

It integrates process control code with `signal.h`, resource usage reporting, and libc wait syscall wrappers. Shells, supervisors, and test harnesses include this header directly.

## Risks

Wait status macros must match kernel encoding and historical Unix behavior. Transparent union handling for status arguments and feature-gated `waitid`/`wait4` declarations are parser and ABI risk points.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/wait.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
