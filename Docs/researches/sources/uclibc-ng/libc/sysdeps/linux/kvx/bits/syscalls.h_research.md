# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/syscalls.h` supplies architecture-specific bits header definitions consumed by generic uClibc headers The file has 80 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `register long _ret __asm__("r0");`, `register unsigned long _scno __asm__("r6") = name;`, `__asm__ __volatile__("scall %[r_scno]"`, `register long _a2 __asm__("r1") = (long) a2;`, `register long _a3 __asm__("r2") = (long) a3;`, `register long _a4 __asm__("r3") = (long) a4;`, `register long _a5 __asm__("r4") = (long) a5;`, `register long _a6 __asm__("r5") = (long) a6;. Important preprocessor definitions include _BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS`, `ASM_CLOBBER_6`, `ASM_CLOBBER_5`, `ASM_CLOBBER_4`, `ASM_CLOBBER_3`, `ASM_CLOBBER_2`, `ASM_CLOBBER_1`, `ASM_CLOBBER_0`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `ASM_ARGS_2`, `LOAD_ARGS_3`, `ASM_ARGS_3`, `LOAD_ARGS_4`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

It also depends on the `kvx` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `kvx` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is kvx`.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly. Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Syscall-wrapper signals include forced failing syscalls to confirm `errno`, plus successful smoke calls on a matching kernel or emulator. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
