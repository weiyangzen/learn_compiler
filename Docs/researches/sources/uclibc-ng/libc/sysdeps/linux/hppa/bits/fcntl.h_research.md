# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/bits/fcntl.h

## Purpose
Defines hppa-specific private libc header content for `fcntl.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 239 lines / 8821 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- C functions/prototypes: `sync_file_range`.
- Types and layouts: `flock`, `flock64`, `iovec`.
- Important macros/constants: `O_RDONLY = 00000000`, `O_WRONLY = 00000001`, `O_RDWR = 00000002`, `O_ACCMODE = 00000003`, `O_APPEND = 00000010`, `O_BLKSEEK = 00000100 /* HPUX only */`, `O_CREAT = 00000400 /* not fcntl */`, `O_TRUNC = 00001000 /* not fcntl */`, `O_EXCL = 00002000 /* not fcntl */`, `O_ASYNC = 00020000`, `O_SYNC = 00100000`, `O_NONBLOCK = 00200004 /* HPUX has separate NDELAY & NONBLOCK */`, `O_NDELAY = O_NONBLOCK`, `O_NOCTTY = 00400000 /* not fcntl */`, `O_DIRECTORY = 00010000 /* Must be a directory. */`, `O_NOFOLLOW = 00000200 /* Do not follow links. */`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<sys/types.h>`, `<bits/uio.h>`, `<bits/fcntl-linux.h>`.
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
