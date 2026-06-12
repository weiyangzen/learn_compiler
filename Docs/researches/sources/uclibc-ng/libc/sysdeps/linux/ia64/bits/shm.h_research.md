# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/shm.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/shm.h` defines ia64 System V shared-memory constants, alignment, and descriptor structures. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `SHM_R`, `SHM_W`, `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, `SHM_LOCK`, `SHM_UNLOCK`, `SHMLBA`, `SHM_STAT`, `SHM_INFO`, `SHM_DEST`, `SHM_LOCKED`, `SHM_HUGETLB`, `SHM_NORESERVE. Important structures include shmid_ds`, `ipc_perm`, `shminfo`, `shm_info. Typedefs include typedef unsigned long int shmatt_t`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <sys/types.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
