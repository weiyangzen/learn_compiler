# Research: sources/musl/include/sys/epoll.h

## Purpose
Declares Linux epoll creation/control/wait APIs, event records, flags, and busy-poll ioctl parameters. The file has 81 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `epoll_data_t`. Public records/enums include `EPOLL_EVENTS`, `epoll_data`, `epoll_event`, `epoll_params`. Function declarations include `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `epoll_pwait`. Representative object-like macros/constants include `EPOLL_CLOEXEC`, `EPOLL_NONBLOCK`, `EPOLLIN`, `EPOLLPRI`, `EPOLLOUT`, `EPOLLRDNORM`, `EPOLLNVAL`, `EPOLLRDBAND`, `EPOLLWRNORM`, `EPOLLWRBAND`, `EPOLLMSG`, `EPOLLERR`, `EPOLLHUP`, `EPOLLRDHUP`, `EPOLL_CTL_ADD`, `EPOLL_CTL_DEL`, `EPOLL_CTL_MOD`, `EPOLL_IOC_TYPE`, `EPIOCSPARAMS`, `EPIOCGPARAMS`. Function-like macros include `EPOLLEXCLUSIVE`, `EPOLLWAKEUP`, `EPOLLONESHOT`, `EPOLLET`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `sys/types.h`, `sys/ioctl.h`, `fcntl.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `sigset_t`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `sys/types.h`, `sys/ioctl.h`, `fcntl.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/sys/epoll.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
