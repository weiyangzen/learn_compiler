# Research: sources/valgrind/memcheck/tests/x86-solaris/scalar.c

## Purpose
This is the x86 Solaris-specific scalar syscall argument test. It exercises Solaris 64-bit file/stat and LWP syscalls with undefined scalar values and invalid memory pointers.

## Important APIs and Data Structures
The file uses `../solaris/scalar.h` indirectly through local `scalar.h`, raw `SYS_*` syscall constants, helper functions marked `noinline`, `struct statvfs64`, and global `x0` from the Solaris scalar harness. Helpers split repeated syscall variants so Memcheck does not merge diagnostics.

## Control Flow
`main` initialises `x0` from uninitialised heap memory, then invokes a sequence of syscall checks. `sys_openat64`, `sys_openat642`, `sys_statvfs64`, and `sys_statvfs642` isolate multi-variant tests. The successful `statvfs64("/")` path also probes uninitialised padding after returned strings.

## Dependencies
It depends on Solaris syscall numbers, `<sys/fcntl.h>`, `<sys/lwp.h>`, `<sys/statvfs.h>`, libc string functions, and Valgrind's Solaris scalar macros.

## Integration Points
The file is built as `scalar` by the x86 Solaris Makefile and shares expected stderr with the Memcheck syscall wrapper suite. Obsolete syscalls are delegated to `scalar_obsolete.c`.

## Risks
Solaris versus illumos syscall availability and `statvfs64` structure layout can change expected behavior. The padding checks deliberately read memory after returned strings, making diagnostics sensitive to libc/kernel filling rules.

## Test/Build Signals
A passing run emits `GO` headers for each syscall, expected Memcheck scalar/memory diagnostics, and no unexpected assertion or errno mismatch.
