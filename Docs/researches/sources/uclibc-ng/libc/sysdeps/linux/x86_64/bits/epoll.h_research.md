# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/epoll.h

## Purpose

`bits/epoll.h` supplies x86_64 epoll flag values and event packing details.

## Important APIs and Data Structures

Visible declarations include macros `EPOLL_CLOEXEC`, `EPOLL_NONBLOCK`, `__EPOLL_PACKED`, types or tagged layouts none detected, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the epoll creation flags and packed event-layout annotations visible to libc internals or applications; notable gates are `_SYS_EPOLL_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Packed layout and flag values must match the kernel; otherwise `epoll_ctl` and `epoll_wait` users see corrupted event data or unsupported flags.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
