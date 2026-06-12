# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/shm.h

## Purpose
Defines csky-specific private libc header content for `shm.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 93 lines / 2799 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- C functions/prototypes: `__getpagesize`.
- Types and layouts: `shmatt_t`, `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`.
- Important macros/constants: `SHM_R = 0400		/* or S_IRUGO from <linux/stat.h> */`, `SHM_W = 0200		/* or S_IWUGO from <linux/stat.h> */`, `SHM_RDONLY = 010000		/* attach read-only else read-write */`, `SHM_RND = 020000		/* round attach address to SHMLBA */`, `SHM_REMAP = 040000		/* take-over region on attach */`, `SHM_LOCK = 11		/* lock segment (root only) */`, `SHM_UNLOCK = 12		/* unlock segment (root only) */`, `SHMLBA = (__getpagesize () << 2)`, `SHM_STAT = 13`, `SHM_INFO = 14`, `SHM_DEST = 01000	/* segment will be destroyed on last detach */`, `SHM_LOCKED = 02000   /* segment will not be swapped */`, `SHM_HUGETLB = 04000	/* segment is mapped via hugetlb */`, `SHM_NORESERVE = 010000	/* don't check for reservations */`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<bits/types.h>`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
