# Research: sources/valgrind/include/vki/vki-scnums-s390x-linux.h

## Purpose

`vki-scnums-s390x-linux.h` defines Linux syscall numbers for IBM s390x guests. It maps the s390 syscall table into Valgrind's `__NR_*` constants so the s390x dispatcher can recognize guest kernel calls.

## Important APIs/Data Structures

- The exported interface is a flat `__NR_*` macro table sourced from the s390 syscall table.
- It covers core Unix/Linux syscalls, s390 historical numbering, 64-bit-compatible file operations, signals, sockets, epoll, timers, inotify, extended attributes, process VM syscalls, `statx`, `io_pgetevents`, `rseq`, and newer futex/syscall additions.
- The file contains a conditional `#ifndef __s390x__` area near the end for names that should only be defined when not compiling as native s390x.

## Control Flow

There is no executable control flow. Inclusion defines the syscall numbers inside an include guard. The only notable preprocessor control beyond the guard is the native-compiler conditional at the end, which avoids conflicting definitions for selected names on s390x host builds.

## Dependencies

The values are derived from `linux/arch/s390/kernel/syscalls/syscall.tbl`. The header depends on Valgrind selecting it for s390x Linux targets and on the native compiler environment for the `__s390x__` conditional. Wrapper code must pair the numeric table with s390x register and ABI conventions.

## Integration Points

s390x syscall interception uses this header to map the guest syscall number to Valgrind wrapper logic. The native conditional helps when building tools on s390x systems that may already define related syscall names. The constants integrate with generic Linux wrappers for shared syscall behavior and s390x-specific code for ABI details.

## Risks

s390x has distinct historical syscall numbering and some compatibility behavior, so generic tables cannot be substituted. Conditional definitions can hide names in native builds if wrapper code expects them unconditionally. As with other syscall tables, numeric drift causes wrong wrapper dispatch or unknown-syscall reports.

## Test/Build Signals

Build signals include successful cross and native s390x Linux compilation, including the `__s390x__` conditional path. Runtime signals include correct wrapper selection for basic process/file syscalls, signal setup, socket operations, `statx`, `rseq`, and newer futex-related syscalls.
