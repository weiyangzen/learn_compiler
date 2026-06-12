# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/shm.h

## Purpose

`bits/shm.h` defines x86_64 System V shared-memory flags, alignment, and descriptor structures.

## Important APIs and Data Structures

Visible declarations include macros `SHM_R`, `SHM_W`, `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, `SHM_LOCK`, `SHM_UNLOCK`, `SHMLBA`, `SHM_STAT`, `SHM_INFO`, `SHM_DEST`, `SHM_LOCKED`, `SHM_HUGETLB`, `SHM_NORESERVE`, `types or tagged layouts shmatt_t`, `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/types.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `shmid_ds`, `shminfo`, `shm_info`, `permission bits`, `and attach flags visible to libc internals or applications; notable gates are _SYS_SHM_H`, `__WORDSIZE == 32`, `__USE_MISC`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `bits/types.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Shared-memory ABI risk centers on `time_t`, `segment-size fields`, `and SHMLBA; mismatches affect shmat`, `shmctl`, and application structure interpretation.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
