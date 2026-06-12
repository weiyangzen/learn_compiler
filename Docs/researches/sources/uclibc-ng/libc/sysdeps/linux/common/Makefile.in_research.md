# Research: sources/uclibc-ng/libc/sysdeps/linux/common/Makefile.in

## Purpose
Selects and orders C sources from the Linux common sysdeps directory for the libc build based on uClibc feature options, architecture capabilities, and threading/runtime settings.

## Important APIs/Data Structures
Important make variables include `COMMON_DIR`, `COMMON_OUT`, `CSRC-y`, `CSRC-`, `CSRC_LFS`, `COMMON_SRC`, `COMMON_OBJ`, `libc-y`, `libc-static-*`, `libc-nonshared-*`, `and libc-nomulti-*`.

## Control Flow
The make logic starts from all local `.c` files, filters or reorders large-file sources, conditionally adds Linux-specific/realtime/epoll/xattr/profiling/deprecated sources, removes thread-provided or arch-provided objects, sets stack-protector flags for SSP files, then appends object paths to libc build variables.

## Dependencies
Depends on build configuration symbols such as `UCLIBC_LINUX_SPECIFIC`, `UCLIBC_HAS_REALTIME`, `UCLIBC_HAS_ADVANCED_REALTIME`, `UCLIBC_HAS_THREADS_NATIVE`, `ARCH_HAS_DEPRECATED_SYSCALLS`, `ARCH_USE_MMU`, `TARGET_ARCH`, and pthread object lists.

## Integration Points
This is the integration point that decides which syscall wrappers and ABI support files from this directory become part of libc, nonshared libc, or static support libraries.

## Risks
Conditional source selection is a common source of missing symbols, duplicate objects, or wrong fallback paths, especially around `*64.c`, `NPTL-provided files`, `vfork.c`, and realtime/time64 wrappers.

## Test/Build Signals
Build matrix coverage is the key signal: exercise Linux-specific on/off, realtime on/off, native threads, SSP, MMU/no-MMU, deprecated syscall architectures, and at least one 32-bit large-file target.

