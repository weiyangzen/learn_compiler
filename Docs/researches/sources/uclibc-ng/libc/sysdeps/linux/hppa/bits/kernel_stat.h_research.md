# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/bits/kernel_stat.h

## Purpose
Defines hppa-specific private libc header content for `kernel_stat.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 61 lines / 1624 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `stat`, `kernel_stat`, `timespec`, `that`, `kernel_stat64`.
- Important macros/constants: `_BITS_STAT_STRUCT_H` = `struct kernel_stat {`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Integrates with filesystem APIs and any compatibility conversion layer using kernel_stat structures.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.
- Timestamp, inode, device, and padding conversions must match both old and 64-bit stat ABI variants.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
- Runtime signal: compare stat/fstat/lstat and 64-bit variants on regular files, symlinks, large inode values, and timestamp fields.
