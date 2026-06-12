# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/bits/syscalls.h` supplies architecture-specific bits header definitions consumed by generic uClibc headers The file has 120 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `register int _result __asm__ ("D0Re0")`, `_nr __asm__ ("D1Re0");`, `__asm__ volatile ("SWITCH #0x440001 ! syscall " #name`, `register int _a1 __asm__ ("D1Ar1") = (int) (_t1);`, `register int _a2 __asm__ ("D0Ar2") = (int) (_t2);`, `register int _a3 __asm__ ("D1Ar3") = (int) (_t3);`, `register int _a4 __asm__ ("D0Ar4") = (int) (_t4);`, `register int _a5 __asm__ ("D1Ar5") = (int) (_t5);`, `register int _a6 __asm__ ("D0Ar6") = (int) (_t6);. Important preprocessor definitions include _BITS_SYSCALLS_H`, `SYS_ify`, `DO_CALL`, `INLINE_SYSCALL_NCS`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `PREP_ARGS_0`, `PREP_ARGS_1`, `PREP_ARGS_2`, `PREP_ARGS_3`, `PREP_ARGS_4`, `PREP_ARGS_5`, `PREP_ARGS_6`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1. The file directly includes or imports #include <errno.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <errno.h>`. It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is metag`.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly. Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Syscall-wrapper signals include forced failing syscalls to confirm `errno`, plus successful smoke calls on a matching kernel or emulator. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
