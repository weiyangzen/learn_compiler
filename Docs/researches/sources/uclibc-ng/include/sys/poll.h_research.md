# Research: sources/uclibc-ng/include/sys/poll.h

## Purpose

`sources/uclibc-ng/include/sys/poll.h defines struct pollfd`, `nfds_t`, `and declares poll`. In this subset it should be read as part of the poll multiplexing API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_POLL_H 1`

Important type declarations include:
- `typedef unsigned long int nfds_t;`
- `struct pollfd`

Exported or inline callable declarations include:
- `extern int poll (struct pollfd *__fds, nfds_t __nfds, int __timeout);`
- `extern int ppoll (struct pollfd *__fds, nfds_t __nfds, const struct timespec *__timeout, const __sigset_t *__ss);`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_POLL_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_GNU` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/poll.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Event loops use it as a scalable alternative to select.

## Risks

Event bit constants and `nfds_t` width must match `bits/poll.h` and libc syscall expectations.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/poll.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
