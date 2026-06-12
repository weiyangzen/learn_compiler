# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/syscalls.h

## Purpose
Defines csky-specific private libc header content for `syscalls.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 121 lines / 4860 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Important macros/constants: `_BITS_SYSCALLS_H = #ifndef _SYSCALL_H`, `INLINE_SYSCALL_NCS(name`, `nr`, `args...) = \`, `INTERNAL_SYSCALL_NCS(name`, `err`, `nr`, `args...) = \`, `INTERNAL_SYSCALL_ERROR_P(val`, `err) = \`, `LOAD_ARGS_0() = #define ASM_ARGS_0`, `LOAD_ARGS_1(a1) = \`, `ASM_ARGS_1 = ASM_ARGS_0`, `"r" (_a1)`, `LOAD_ARGS_2(a1`, `a2) = \`, `ASM_ARGS_2 = ASM_ARGS_1`, `"r" (_a2)`, `LOAD_ARGS_3(a1`, `a2`, `a3) = \`, `ASM_ARGS_3 = ASM_ARGS_2`, `"r" (_a3)`, `LOAD_ARGS_4(a1`, `a2`, `a3`, `a4) = \`, `ASM_ARGS_4 = ASM_ARGS_3`, `"r" (_a4)`, `LOAD_ARGS_5(a1`, `a2`, `a3`, `a4`, `a5) = \`, `ASM_ARGS_5 = ASM_ARGS_4`, `"r" (_v1)`, `LOAD_ARGS_6(a1`, `a2`, `a3`, `a4`, `a5`, `a6) = \`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Undefines unsupported kernel numbers/features: `__NR_iopl`, `__NR_vm86`, `INTERNAL_SYSCALL_NCS`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Integrates with generated syscall wrappers throughout libc.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.
- Incorrect syscall numbering, argument placement, or error-range checks will affect many libc wrappers at once.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
- Runtime signal: call known-success and known-failing syscalls and confirm return values and errno translation.
