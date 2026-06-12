# Research: sources/uclibc-ng/libc/sysdeps/linux/m68k/__syscall_error.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/m68k/__syscall_error.c` centralizes conversion of negative kernel syscall returns into libc `errno` and a `-1` return value for the `m68k` Linux uClibc port. The file has 19 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `long __syscall_error(void) attribute_hidden;`, `long __syscall_error(void)`, `register int err_no __asm__("%d0");. The file directly includes or imports #include <errno.h>`, `#include <features.h>`.

## Control Flow

Control flow reads the negated kernel error value, stores it in `errno`, and returns `-1` to the caller.

## Dependencies

Direct dependencies are `#include <errno.h>`, `#include <features.h>. It also depends on the m68k Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of m68k` register names and calling conventions.

## Integration Points

This source is selected by the `m68k` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `m68k` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Syscall-wrapper signals include forced failing syscalls to confirm `errno`, plus successful smoke calls on a matching kernel or emulator.
