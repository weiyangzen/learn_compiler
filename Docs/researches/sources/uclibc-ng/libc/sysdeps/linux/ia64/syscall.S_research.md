# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/syscall.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/syscall.S` provides the variadic generic `syscall` entry point for IA-64 for the `ia64` Linux uClibc port. The file has 29 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `ENTRY(syscall)`. The file directly includes or imports `#include "sysdep.h"`.

## Control Flow

Execution shifts the user-provided syscall number and arguments into the kernel abi registers, performs the syscall, and returns or branches to syscall-error handling.

## Dependencies

Direct dependencies are `#include "sysdep.h"`. It also depends on the `ia64` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `ia64` register names and calling conventions.

## Integration Points

This source is selected by the `ia64` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly.

## Test and Build Signals

Build signal: configure uClibc for `ia64` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Syscall-wrapper signals include forced failing syscalls to confirm `errno`, plus successful smoke calls on a matching kernel or emulator.
