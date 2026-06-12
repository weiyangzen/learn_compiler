# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/bits/kernel_types.h

## Purpose
Defines frv-specific private libc header content for `kernel_types.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 47 lines / 1445 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `__kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`.
- Important macros/constants: `_ASM_POSIX_TYPES_H` = `typedef unsigned short	__kernel_dev_t;`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
