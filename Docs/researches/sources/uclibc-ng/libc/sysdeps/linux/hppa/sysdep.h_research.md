# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/sysdep.h

## Purpose
Centralizes hppa low-level syscall, assembly, and error-handling conventions shared by libc wrappers. The source is 357 lines / 11656 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `syscall_name`, `name`, `...`, `name`, `syscall_name`, `args`, `syscall_name`, `args`.
- Important macros/constants: `_LINUX_HPPA_SYSDEP_H = 1`, `ASM_LINE_SEP = !`, `SYS_ify(syscall_name) = (__NR_##syscall_name)`, `TREG = 4`, `SAVE_PIC(SREG) = \`, `LOAD_PIC(LREG) = \`, `TREG_ASM = "%r4" /* Cant clobber r3`, `it holds framemarker */`, `SAVE_ASM_PIC = "       copy %%r19`, `%" TREG_ASM "\n"`, `LOAD_ASM_PIC = "       copy %" TREG_ASM "`, `%%r19\n"`, `CLOB_TREG = TREG_ASM ,`, `PIC_REG_DEF = register unsigned long __r19 asm("r19");`, `PIC_REG_USE =`, `"r" (__r19)`, `ALIGNARG(log2) = log2`, `SYS_ify(syscall_name) = __NR_##syscall_name`, `L(name) = .L##name`, `SYSCALL_ERROR_LABEL = 0f`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<common/sysdep.h>`, `<sys/syscall.h>`, `<errno.h>`, `<sysdep.h>`.
- Undefines unsupported kernel numbers/features: `ASM_LINE_SEP`, `SYS_ify`, `L`, `ENTRY`, `END`, `PSEUDO`, `PSEUDO_END`, `PSEUDO_END_NOERRNO`.
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.
- Integrates with generated syscall wrappers throughout libc.

## Risks
- Incorrect syscall numbering, argument placement, or error-range checks will affect many libc wrappers at once.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Runtime signal: call known-success and known-failing syscalls and confirm return values and errno translation.
