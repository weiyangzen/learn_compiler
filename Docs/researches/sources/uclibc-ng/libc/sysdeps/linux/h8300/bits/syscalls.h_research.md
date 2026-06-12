# Research: sources/uclibc-ng/libc/sysdeps/linux/h8300/bits/syscalls.h

## Purpose
Defines h8300-specific private libc header content for `syscalls.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 86 lines / 2989 bytes and belongs to the H8/300 Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Important macros/constants: `_BITS_SYSCALLS_H = #ifndef _SYSCALL_H`, `ASMFMT_0 = #define ASMFMT_1`, `"g"(er1)`, `ASMFMT_2 =`, `"g"(er1)`, `"g"(er2)`, `ASMFMT_3 =`, `"g"(er1)`, `"g"(er2)`, `"g"(er3)`, `ASMFMT_4 =`, `"g"(er1)`, `"g"(er2)`, `"g"(er3)`, `"g"(er4)`, `ASMFMT_5 =`, `"g"(er1)`, `"g"(er2)`, `"g"(er3)`, `"g"(er4)`, `"g"(er5)`, `ASMFMT_6 =`, `"g"(er1)`, `"g"(er2)`, `"g"(er3)`, `"g"(er4)`, `"m"(er5)`, `"m"(er6)`, `SUBSTITUTE_ARGS_0() = do {} while(0);`, `SUBSTITUTE_ARGS_1(arg1) = \`, `SUBSTITUTE_ARGS_2(arg1`, `arg2) = \`, `SUBSTITUTE_ARGS_3(arg1`, `arg2`, `arg3) = \`, `SUBSTITUTE_ARGS_4(arg1`, `arg2`, `arg3`, `arg4) = \`, `SUBSTITUTE_ARGS_5(arg1`, `arg2`, `arg3`, `arg4`, `arg5) = \`, `SUBSTITUTE_ARGS_6(arg1`, `arg2`, `arg3`, `arg4`, `arg5`, `arg6) = \`, `LOAD_ARGS_0 = #define LOAD_ARGS_1`, `LOAD_ARGS_2 = #define LOAD_ARGS_3`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<errno.h>`.
- Depends on the h8300 Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Integrates with generated syscall wrappers throughout libc.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.
- Incorrect syscall numbering, argument placement, or error-range checks will affect many libc wrappers at once.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng h8300 sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
- Runtime signal: call known-success and known-failing syscalls and confirm return values and errno translation.
