# Research: sources/valgrind/memcheck/tests/x86-solaris/scalar_obsolete.c

## Purpose
This file tests x86 Solaris/illumos syscalls that exist on illumos but were removed from Solaris 11.

## Important APIs and Data Structures
It includes the shared Solaris scalar harness, uses `SYS_stat64`, `SYS_lstat64`, `SYS_fstat64`, and `SYS_open64`, and defines `noinline` helpers for two- and three-argument `open64` variants.

## Control Flow
`main` creates undefined-zero `x0`, runs stat/lstat/fstat syscall probes, then calls the `open64` helper variants. Each block uses `GO`, `SY`, and `FAIL` with expected scalar/memory counts.

## Dependencies
The test depends on illumos-only syscall availability, `<sys/fcntl.h>`, and the shared Solaris scalar test macros.

## Integration Points
`Makefile.am` compiles this program only when `SOLARIS_OLD_SYSCALLS` is enabled. The main x86 Solaris scalar test notes these syscall numbers are covered here.

## Risks
Running on Solaris versions without the obsolete syscalls is unsupported and handled by the build conditional. Error coalescing is mitigated by helper functions but remains a Memcheck-output concern.

## Test/Build Signals
Successful inclusion under illumos builds produces expected scalar/memory diagnostics for the obsolete syscall wrappers and no assertion failures.
