# Research: sources/musl/arch/microblaze/kstat.h

## Purpose
This 21-line musl header for the `microblaze` port, describes the kernel stat structure layout that musl translates into public stat results. It belongs to the musl architecture internals surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- No macros or constants are declared in this file.
- `kstat`

Key extracted surface: structures/unions: `kstat`.

## Control Flow
This header has compile-time control flow: the C preprocessor selects constants, types, and inline helper bodies when a public or internal musl header includes it. Runtime behavior exists only where inline functions or assembly macros are emitted into consuming translation units.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/microblaze` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with architecture-specific libc startup, syscall, threading, dynamic linker, or ABI code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
