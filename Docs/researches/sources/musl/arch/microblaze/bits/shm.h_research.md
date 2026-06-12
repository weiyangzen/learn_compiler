# Research: sources/musl/arch/microblaze/bits/shm.h

## Purpose
This 31-line musl header for the `microblaze` port, defines SysV shared-memory structures, flags, and limits for this ABI. It belongs to the SysV shared memory APIs surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `SHMLBA`
- `shmid_ds`
- `ipc_perm`
- `shminfo`
- `shm_info`

Key extracted surface: macros/constants: `SHMLBA`; structures/unions: `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/microblaze` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with shmctl(), shmget(), and shmat(). In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
