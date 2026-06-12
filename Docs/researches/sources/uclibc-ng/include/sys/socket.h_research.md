# Research: sources/uclibc-ng/include/sys/socket.h

## Purpose

`sources/uclibc-ng/include/sys/socket.h` declares socket address types, message headers, shutdown constants, and the user-space socket function family. In this subset it should be read as part of the POSIX/BSD socket API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SOCKET_H 1`
- `#define __need_size_t`
- `#define SHUT_RD SHUT_RD`
- `#define SHUT_WR SHUT_WR`
- `#define SHUT_RDWR SHUT_RDWR`

Important type declarations include:
- `struct osockaddr`
- `enum`
- `typedef union { __SOCKADDR_ALLTYPES`
- `typedef union { __SOCKADDR_ALLTYPES`
- `struct mmsghdr`
- `struct msghdr msg_hdr; /* Actual message header. */`

Exported or inline callable declarations include:
- `extern int socket (int __domain, int __type, int __protocol) __THROW;`
- `extern int socketpair (int __domain, int __type, int __protocol, int __fds[2]) __THROW;`
- `extern int bind (int __fd, __CONST_SOCKADDR_ARG __addr, socklen_t __len) __THROW;`
- `extern int getsockname (int __fd, __SOCKADDR_ARG __addr, socklen_t *__restrict __len) __THROW;`
- `extern int connect (int __fd, __CONST_SOCKADDR_ARG __addr, socklen_t __len);`
- `extern int getpeername (int __fd, __SOCKADDR_ARG __addr, socklen_t *__restrict __len) __THROW;`
- `extern ssize_t send (int __fd, const void *__buf, size_t __n, int __flags);`
- `extern ssize_t recv (int __fd, void *__buf, size_t __n, int __flags);`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SOCKET_H`, `__need_size_t)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_BSD`, `__USE_MISC`, `__USE_XOPEN` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/uio.h>`, `#include <stddef.h>`, `#include <bits/socket.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It is the main networking entry point for applications and a dependency of Unix-domain socket headers and socket helpers. It coordinates with `bits/socket.h`, `sys/uio.h`, `stddef.h`, and libc syscall wrappers.

## Risks

Socket ABI risk centers on `socklen_t`, `struct sockaddr compatibility`, `transparent union behavior`, `ancillary-data layout`, `and feature-gated calls such as sendmmsg/recvmmsg`. Incorrect declarations break both compile-time type checks and runtime syscall marshalling.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/socket.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
