# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sys/epoll.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sys/epoll.h` is a common Linux uClibc header for epoll event and control ABI. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Public prototypes include `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `epoll_pwait`.

Data declarations cover structs `epoll_event`, `epoll_params`, `to; enums EPOLL_EVENTS; typedefs sigset_t`.

Important macros/constants include `EPOLLIN`, `EPOLLPRI`, `EPOLLOUT`, `EPOLLRDNORM`, `EPOLLRDBAND`, `EPOLLWRNORM`, `EPOLLWRBAND`, `EPOLLMSG`, `EPOLLERR`, `EPOLLHUP`, `EPOLLRDHUP`, `EPOLLONESHOT`, `EPOLLET`, `EPOLL_CTL_ADD`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `stdint.h`, `sys/ioctl.h`, `sys/types.h`, `bits/sigset.h`, `bits/epoll.h`.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
