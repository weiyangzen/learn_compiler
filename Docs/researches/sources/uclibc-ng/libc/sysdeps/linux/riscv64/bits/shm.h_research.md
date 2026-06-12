# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/bits/shm.h

## Purpose
This header provides `riscv64`-specific Linux constants and public data structures for a system-call family. It bridges uClibc public headers to kernel flag values for mmap, IPC, descriptor, polling, notification, or socket APIs.

## Important APIs/Data Structures
- Macros/constants: `SHM_R`, `SHM_W`, `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, `SHM_LOCK`, `SHM_UNLOCK`, `SHMLBA`, `SHM_STAT`, `SHM_INFO`, `SHM_DEST`, `SHM_LOCKED`, `SHM_HUGETLB`, `SHM_NORESERVE`.
- Typedefs: `shmatt_t`.
- Structs: `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `bits/types.h`. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `riscv64` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear. Layout-sensitive structs should be checked with sizeof/offsetof tests against kernel UAPI expectations or existing ABI baselines.
