# Research: sources/uclibc-ng/libc/misc/sysvipc/shm.c

## Purpose

`shm.c is the shared implementation for System V shared-memory APIs selected by L_shmat`, `L_shmctl`, `L_shmdt`, `and L_shmget` wrappers.

## Important APIs and Data Structures

Important APIs are `shmat`, `shmctl`, `shmdt`, `and shmget. Data structures include struct shmid_ds`, `optional time64 helper union`, `and the legacy multiplexer return-address scratch raddr used by fallback shmat`.

## Control Flow

`shmat` uses a direct architecture syscall when available, including `__NR_osf_shmat` mapping, or calls the legacy IPC multiplexer and returns either the syscall return value or the returned attach address depending on the SHMLBA error range. `shmctl` direct path ORs `cmd` with `__IPC_64` and reconstructs time fields on selected MIPS time64 builds; fallback uses `__syscall_ipc`. `shmdt` and `shmget` choose direct syscalls or multiplexer calls.

## Dependencies

It depends on `<sys/shm.h>`, `<syscall.h>`, `<unistd.h> for fallback SHMLBA needs`, `<stdlib.h>`, `<errno.h>`, `and private ipc.h`.

## Integration Points

Wrapper files include this implementation to expose shared-memory symbols. It integrates libc with both modern direct shared-memory syscalls and the old `ipc` multiplexer ABI.

## Risks

The fallback `shmat` return decoding is architecture-sensitive and depends on `SHMLBA`. Time64 field reconstruction is architecture-gated and must match kernel layout. Shared memory address hints and flags are inherently platform-sensitive.

## Test/Build Signals

Build signals are all four wrapper objects across direct and multiplexer syscall configurations. Tests should cover create, attach, detach, control/stat/remove, invalid ids, and time fields on supported 32-bit time64 targets.
