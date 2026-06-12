# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/bits/fcntl.h

## Purpose
Defines frv-specific private libc header content for `fcntl.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 231 lines / 8363 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- C functions/prototypes: `sync_file_range`.
- Types and layouts: `flock`, `flock64`, `iovec`.
- Important macros/constants: `O_ACCMODE = 0003`, `O_RDONLY = 00`, `O_WRONLY = 01`, `O_RDWR = 02`, `O_CREAT = 0100	/* not fcntl */`, `O_EXCL = 0200	/* not fcntl */`, `O_NOCTTY = 0400	/* not fcntl */`, `O_TRUNC = 01000	/* not fcntl */`, `O_APPEND = 02000`, `O_NONBLOCK = 04000`, `O_NDELAY = O_NONBLOCK`, `O_SYNC = 010000`, `O_FSYNC = O_SYNC`, `O_ASYNC = 020000`, `O_DIRECTORY = 0200000	/* Must be a directory.  */`, `O_NOFOLLOW = 0400000	/* Do not follow links.  */`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<sys/types.h>`, `<bits/uio.h>`, `<bits/fcntl-linux.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
