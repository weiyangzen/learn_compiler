# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/bits/stat.h

## Purpose
Defines frv-specific private libc header content for `stat.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 186 lines / 6426 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `stat`, `timespec`, `stat64`.
- Important macros/constants: `_BITS_STAT_H = /* Versions of the struct stat' data structure.  */`, `_STAT_VER_KERNEL = 0`, `_STAT_VER_LINUX = 0`, `_STAT_VER = _STAT_VER_LINUX	/* The one defined below.  */`, `_MKNOD_VER_LINUX = 1`, `_MKNOD_VER_SVR4 = 2`, `_MKNOD_VER = _MKNOD_VER_LINUX /* The bits defined below.  */`, `st_atime = st_atim.tv_sec	/* Backward compatibility.  */`, `st_mtime = st_mtim.tv_sec`, `st_ctime = st_ctim.tv_sec`, `_STATBUF_ST_BLKSIZE = #define _STATBUF_ST_RDEV`, `__S_IFMT = 0170000	/* These bits determine file type.  */`, `__S_IFDIR = 0040000	/* Directory.  */`, `__S_IFCHR = 0020000	/* Character device.  */`, `__S_IFBLK = 0060000	/* Block device.  */`, `__S_IFREG = 0100000	/* Regular file.  */`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Integrates with filesystem APIs and any compatibility conversion layer using kernel_stat structures.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.
- Timestamp, inode, device, and padding conversions must match both old and 64-bit stat ABI variants.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
- Runtime signal: compare stat/fstat/lstat and 64-bit variants on regular files, symlinks, large inode values, and timestamp fields.
