# Research: sources/uclibc-ng/libc/sysdeps/linux/lm32/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/lm32/bits/syscalls.h` supplies architecture-specific bits header definitions consumed by generic uClibc headers The file has 59 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `register int __ret __asm__("r1");`, `register int _scno __asm__("r8") = name;`, `__asm__ __volatile__("scall"`, `register int __a1 __asm__("r1") = _a1`, `register int __a2 __asm__("r2") = _a2`, `register int __a3 __asm__("r3") = _a3`, `register int __a4 __asm__("r4") = _a4`, `register int __a5 __asm__("r5") = _a5. Important preprocessor definitions include _BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `ASM_ARGS_2`, `LOAD_ARGS_3`, `ASM_ARGS_3`, `LOAD_ARGS_4`, `ASM_ARGS_4`, `LOAD_ARGS_5`, `ASM_ARGS_5`, `LOAD_ARGS_6`, `ASM_ARGS_6`, `__SYSCALL_CLOBBERS`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

It also depends on the `lm32` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `lm32` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is lm32`.

## Risks

Syscall argument order, clobber lists, and errno range checks must match the kernel ABI exactly. Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `lm32` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Syscall-wrapper signals include forced failing syscalls to confirm `errno`, plus successful smoke calls on a matching kernel or emulator. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
