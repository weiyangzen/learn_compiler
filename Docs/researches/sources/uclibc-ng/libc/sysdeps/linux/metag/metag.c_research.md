# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/metag.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/metag.c` exposes a MetaG-specific syscall helper for setting the global bit on an address range for the `metag` Linux uClibc port. The file has 11 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `_syscall2(int,metag_setglobalbit,char *,addr,int,mask)`, `_syscall1(void,metag_set_fpu_flags,unsigned int,flags). The file directly includes or imports #include <errno.h>`, `#include <sys/syscall.h>`.

## Control Flow

Control flow is produced by the `_syscall2` macro, which forwards address and mask arguments to `metag_setglobalbit`.

## Dependencies

Direct dependencies are `#include <errno.h>`, `#include <sys/syscall.h>. It also depends on the metag Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of metag` register names and calling conventions.

## Integration Points

This source is selected by the `metag` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Syscall-wrapper signals include forced failing syscalls to confirm `errno`, plus successful smoke calls on a matching kernel or emulator.
