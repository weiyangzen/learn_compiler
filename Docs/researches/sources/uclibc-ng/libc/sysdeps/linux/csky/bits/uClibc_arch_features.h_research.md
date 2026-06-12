# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/uClibc_arch_features.h

## Purpose
Defines csky-specific private libc header content for `uClibc_arch_features.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 54 lines / 1404 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Important macros/constants: `_BITS_UCLIBC_ARCH_FEATURES_H = # define __UCLIBC_ABORT_INSTRUCTION__ ".long 0xffffffff"`, `__UCLIBC_SYSCALL_ALIGN_64BIT__ = #endif`, `__UCLIBC_BROKEN_CREATE_MODULE__ = /* does your target have to worry about older [gs]etrlimit() ? */`, `__UCLIBC_HANDLE_OLDER_RLIMIT__ = /* does your target have an asm .set ? */`, `__UCLIBC_HAVE_ASM_SET_DIRECTIVE__ = /* define if target doesn't like .global */`, `__UCLIBC_HAVE_ASM_WEAK_DIRECTIVE__ = /* define if target supports .weakext */`, `__UCLIBC_HAVE_SIGNED_ZERO__ = /* define if target supports CFI pseudo ops */`, `__UCLIBC_HAVE_ASM_CFI_DIRECTIVES__ = #endif /* _BITS_UCLIBC_ARCH_FEATURES_H */`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Undefines unsupported kernel numbers/features: `__UCLIBC_MMAP_HAS_6_ARGS__`, `__UCLIBC_SYSCALL_ALIGN_64BIT__`, `__UCLIBC_ASM_GLOBAL_DIRECTIVE__`, `__UCLIBC_HAVE_ASM_WEAKEXT_DIRECTIVE__`, `__UCLIBC_HAVE_ASM_GLOBAL_DOT_NAME__`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
