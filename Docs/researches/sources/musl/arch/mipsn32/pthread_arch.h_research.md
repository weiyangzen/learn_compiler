# Research: sources/musl/arch/mipsn32/pthread_arch.h

## Purpose
This 19-line musl header for the `mipsn32` port, defines thread pointer access and thread-control-block offsets needed by musl pthread/TLS internals. It belongs to the musl architecture internals surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- `__get_tp`
- `TLS_ABOVE_TP`
- `GAP_ABOVE_TP`
- `TP_OFFSET`
- `DTP_OFFSET`
- `MC_PC`
- No named structs or typedefs are declared in this file.

Key extracted surface: inline functions: `__get_tp`; macros/constants: `TLS_ABOVE_TP`, `GAP_ABOVE_TP`, `TP_OFFSET`, `DTP_OFFSET`, `MC_PC`.

## Control Flow
Threading control is mostly inline: the code reads or writes the architecture thread pointer and exposes offsets used by TLS, cancellation, and pthread runtime paths.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/mipsn32` before `arch/generic`, so it overrides generic fallbacks with target ABI values. Contains inline assembly and therefore depends on compiler support for the target register names/instruction mnemonics.

## Integration Points
This file integrates with architecture-specific libc startup, syscall, threading, dynamic linker, or ABI code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. Inline assembly constraints are compiler- and register-allocation-sensitive; small edits can compile but fail at runtime on the target architecture. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
