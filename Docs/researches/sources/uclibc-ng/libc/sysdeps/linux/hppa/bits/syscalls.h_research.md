# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/bits/syscalls.h

## Purpose
Defines hppa-specific private libc header content for `syscalls.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 101 lines / 3500 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Important macros/constants: `_BITS_SYSCALLS_H = #ifndef _SYSCALL_H`, `PIC = /* Definition taken from glibc 2.3.3`, `K_STW_ASM_PIC = "       copy %%r19`, `%%r4\n"`, `K_LDW_ASM_PIC = "       copy %%r4`, `%%r19\n"`, `K_USING_GR4 = "%r4",`, `K_STW_ASM_PIC = " \n"`, `K_LDW_ASM_PIC = " \n"`, `K_USING_GR4 = #endif`, `K_CALL_CLOB_REGS = "%r1"`, `"%r2"`, `K_USING_GR4 \`, `INTERNAL_SYSCALL_NCS(name`, `err`, `nr`, `args...) = \`, `K_LOAD_ARGS_0() = #define K_LOAD_ARGS_1(r26)					\`, `K_LOAD_ARGS_2(r26,r25) = \`, `K_LOAD_ARGS_3(r26,r25,r24) = \`, `K_LOAD_ARGS_4(r26,r25,r24,r23) = \`, `K_LOAD_ARGS_5(r26,r25,r24,r23,r22) = \`, `K_LOAD_ARGS_6(r26,r25,r24,r23,r22,r21) = \`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Integrates with generated syscall wrappers throughout libc.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.
- Incorrect syscall numbering, argument placement, or error-range checks will affect many libc wrappers at once.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
- Runtime signal: call known-success and known-failing syscalls and confirm return values and errno translation.
