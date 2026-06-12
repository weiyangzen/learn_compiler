# Research: sources/musl/arch/microblaze/bits/msg.h

## Purpose
This 18-line musl header for the `microblaze` port, defines SysV message queue control structures and constants for this ABI. It belongs to the SysV message queue APIs surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- No macros or constants are declared in this file.
- `msqid_ds`
- `ipc_perm`

Key extracted surface: structures/unions: `msqid_ds`, `ipc_perm`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/microblaze` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with msgctl(), msgsnd(), and msgrcv(). In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
