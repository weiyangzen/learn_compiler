# Research: sources/newlib-cygwin/libgloss/arm/linux-syscalls0.S

## Purpose
This file generates ARM Linux syscall wrapper functions for newlib using assembly macros and the syscall-number table in `linux-syscall.h`.

## Important APIs/Data Structures
It exports underscore-prefixed wrappers such as `_read`, `_write`, `_open`, `_close`, `_brk`, `_fstat`, and `_wait4`, plus non-underscore aliases for many POSIX names. Macro families `SYSCALL0` through `SYSCALL6` generate wrappers. Socket helpers use `_socketcall_tail` and route through `_socketcall`.

## Control Flow
Normal wrappers issue `swi #SYS_name`, then branch to `_set_errno` to translate negative Linux returns into `errno` and `-1`. Five- and six-argument calls save `r4` and `r5` and load extra arguments from the stack before the SWI. Socket wrappers push arguments, pass a socket subcall number and argument block to `_socketcall`, then return through the saved link register.

## Dependencies
It includes `linux-syscall.h` and depends on `_set_errno` from `linux-syscalls1.c`. Socket wrappers depend on the generated `_socketcall` syscall wrapper. Thumb/ARM differences are handled through assembler macros.

## Integration Points
This is the syscall backend for `linux-crt0.c` ARM Linux programs linked with newlib. Public aliases allow libc and application code to call either underscore or normal POSIX names where provided.

## Risks
Register preservation and stack offsets are ABI-sensitive, especially for six-argument calls. Socketcall packing assumes the legacy multiplexed socket syscall. The source contains a `.GLOBAL` spelling in the alias macro, so assembler compatibility should be watched.

## Test/Build Signals
Assembler builds for ARM, Thumb-1, and Thumb-2 are important. Runtime tests should exercise negative errno translation, six-argument `select`/socket paths, and common file syscalls.
