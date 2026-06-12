# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/stat.h

## Purpose
This header fixes `sparc ABI-visible type widths and structure layouts for kernel-facing libc interfaces. Its constants and structs must match the Linux kernel/user ABI so public headers such as <sys/stat.h>`, `<sys/resource.h>`, `or <termios.h>` expose binary-compatible data.

## Important APIs/Data Structures
- Macros/constants: `_STAT_VER_LINUX_OLD`, `_STAT_VER_KERNEL`, `_STAT_VER_SVR4`, `_STAT_VER_LINUX`, `_STAT_VER`, `_MKNOD_VER_LINUX`, `_MKNOD_VER_SVR4`, `_MKNOD_VER`, `st_atime`, `st_mtime`, `st_ctime`, `_STATBUF_ST_BLKSIZE`, `_STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IFMT`, `__S_IFDIR`, `__S_IFCHR`, `__S_IFBLK`, `__S_IFREG`, `__S_IFIFO`, `__S_IFLNK`, `__S_IFSOCK`, `__S_TYPEISMQ`, `__S_TYPEISSEM`, `__S_TYPEISSHM`, `__S_ISUID`, `__S_ISGID`, `__S_ISVTX`, and 5 more.
- Structs: `stat`, `timespec`, `stat64`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear. Layout-sensitive structs should be checked with sizeof/offsetof tests against kernel UAPI expectations or existing ABI baselines.
