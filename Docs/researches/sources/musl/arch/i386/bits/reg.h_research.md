# Research: sources/musl/arch/i386/bits/reg.h

## Purpose
This 17-line musl header for the `i386` port, defines register index constants used by ptrace and debugging interfaces. It belongs to the debugger register numbering surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `EBX`
- `ECX`
- `EDX`
- `ESI`
- `EDI`
- `EBP`
- `EAX`
- `DS`
- `ES`
- `FS`
- `GS`
- `ORIG_EAX`
- `EIP`
- `CS`
- `EFL`
- `UESP`
- `SS`
- No named structs or typedefs are declared in this file.

Key extracted surface: macros/constants: `EBX`, `ECX`, `EDX`, `ESI`, `EDI`, `EBP`, `EAX`, `DS`, `ES`, `FS`, `GS`, `ORIG_EAX`, `EIP`, `CS`, `... 3 more entries`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/i386` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with ptrace and crash tooling. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
