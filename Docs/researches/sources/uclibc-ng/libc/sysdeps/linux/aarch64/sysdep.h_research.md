# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/sysdep.h

## Purpose
defines architecture syscall and assembler support macros.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_LINUX_AARCH64_SYSDEP_H`, `SYS_ify(syscall_name)`, `ASM_SIZE_DIRECTIVE(name)`, `L(name)`, `ENTRY(name)`, `ENTRY_ALIGN(name`, `align)`, `END(name)`, `PSEUDO(name`, `syscall_name`, `args)`, `PSEUDO_END(name)`, `PSEUDO_NOERRNO(name`, `syscall_name`, `args)`, `PSEUDO_END_NOERRNO(name)`, `ret_NOERRNO`, `PSEUDO_ERRVAL(name`, `syscall_name`, `args)`, `PSEUDO_END_ERRVAL(name)`, `ret_ERRVAL`, `SYSCALL_ERROR`, `SYSCALL_ERROR_HANDLER`, `DO_CALL(syscall_name`, `args)`.
- Direct include/build inputs visible in the file: `common/sysdep.h`, `sys/syscall.h`, `errno.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture

## Dependencies
- Direct includes or make includes: `common/sysdep.h`, `sys/syscall.h`, `errno.h`.
- Local code calls or references helper APIs such as `SYS_ify`, `ASM_SIZE_DIRECTIVE`, `L`, `ENTRY`, `C_SYMBOL_NAME`, `C_LABEL`, `ENTRY_ALIGN`, `END`, `PSEUDO`, `DO_CALL`.
- Error paths depend on libc errno storage and the architecture syscall-error convention.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

