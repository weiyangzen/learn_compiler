# Research: sources/musl/arch/microblaze/bits/ipcstat.h

## Purpose
This 1-line musl header for the `microblaze` port, defines kernel IPC permission/stat layouts for SysV IPC translation. It belongs to the SysV IPC conversion code surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `IPC_STAT`
- No named structs or typedefs are declared in this file.

Key extracted surface: macros/constants: `IPC_STAT`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/microblaze` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with msgctl(), semctl(), and shmctl() stat translation. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
