# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/bits/syscalls.h

## Purpose
defines syscall-related target hooks or declarations.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_BITS_SYSCALLS_H`, `SYS_ify(syscall_name)`, `INLINE_SYSCALL(name`, `nr`, `args...)`, `INTERNAL_SYSCALL_DECL(err)`, `INTERNAL_SYSCALL_RAW(name`, `err`, `nr`, `args...)`, `INTERNAL_SYSCALL(name`, `err`, `nr`, `args...)`, `INTERNAL_SYSCALL_AARCH64(name`, `err`, `nr`, `args...)`, `INTERNAL_SYSCALL_ERROR_P(val`, `err)`, `INTERNAL_SYSCALL_ERRNO(val`, `err)`, `ASM_ARGS_0`, `ASM_ARGS_1`, `ASM_ARGS_2`, `ASM_ARGS_3`, `ASM_ARGS_4`, `ASM_ARGS_5`, `ASM_ARGS_6`, `ASM_ARGS_7`, `LOAD_ARGS_0()`.
- Direct include/build inputs visible in the file: `errno.h`.

## Control Flow
- loads syscall arguments according to the architecture calling convention, enters the kernel trap path, and branches to error handling when the return value denotes failure
- Consumers do not execute this file directly; compile-time conditionals choose the definitions that downstream C and assembly code sees.

## Dependencies
- Direct includes or make includes: `errno.h`.
- Local code calls or references helper APIs such as `SYS_ify`, `INLINE_SYSCALL`, `INTERNAL_SYSCALL`, `__builtin_expect`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL_RAW`, `nr`, `volatile`.
- Error paths depend on libc errno storage and the architecture syscall-error convention.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

