# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/typesizes.h

## Purpose
This header fixes `sparc ABI-visible type widths and structure layouts for kernel-facing libc interfaces. Its constants and structs must match the Linux kernel/user ABI so public headers such as <sys/stat.h>`, `<sys/resource.h>`, `or <termios.h>` expose binary-compatible data.

## Important APIs/Data Structures
- Macros/constants: `_BITS_TYPESIZES_H`, `__DEV_T_TYPE`, `__UID_T_TYPE`, `__GID_T_TYPE`, `__INO_T_TYPE`, `__INO64_T_TYPE`, `__MODE_T_TYPE`, `__NLINK_T_TYPE`, `__OFF_T_TYPE`, `__OFF64_T_TYPE`, `__PID_T_TYPE`, `__RLIM_T_TYPE`, `__RLIM64_T_TYPE`, `__BLKCNT_T_TYPE`, `__BLKCNT64_T_TYPE`, `__FSBLKCNT_T_TYPE`, `__FSBLKCNT64_T_TYPE`, `__FSFILCNT_T_TYPE`, `__FSFILCNT64_T_TYPE`, `__ID_T_TYPE`, `__CLOCK_T_TYPE`, `__TIME_T_TYPE`, `__USECONDS_T_TYPE`, `__SUSECONDS_T_TYPE`, `__DADDR_T_TYPE`, `__SWBLK_T_TYPE`, `__KEY_T_TYPE`, `__CLOCKID_T_TYPE`, and 5 more.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
