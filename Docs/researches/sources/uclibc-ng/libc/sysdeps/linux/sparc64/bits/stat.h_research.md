# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/stat.h

## Purpose
Provides SPARC64 libc internal `<bits/stat.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `_STAT_VER_LINUX_OLD=1`, `_STAT_VER_KERNEL=1`, `_STAT_VER_SVR4=2`, `_STAT_VER_LINUX=3`, `_STAT_VER=_STAT_VER_LINUX`, `_MKNOD_VER_LINUX=1`, `_MKNOD_VER_SVR4=2`, `_MKNOD_VER=_MKNOD_VER_LINUX`, `_STATBUF_ST_BLKSIZE=#define _STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IFMT=0170000`, `__S_IFDIR=0040000. Data structures/types include stat`, `timespec`, `stat64`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
