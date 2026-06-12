# Research: sources/musl/arch/aarch64/fp_arch.h

## Purpose
This 25-line musl header for the `aarch64` port, provides floating-point architecture feature hooks used by math code and fenv integration. It belongs to the musl architecture internals surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- `fp_barrierf`
- `fp_barrier`
- `fp_force_evalf`
- `fp_force_eval`
- `fp_barrierf`
- `fp_barrier`
- `fp_force_evalf`
- `fp_force_eval`
- No named structs or typedefs are declared in this file.

Key extracted surface: inline functions: `fp_barrierf`, `fp_barrier`, `fp_force_evalf`, `fp_force_eval`; macros/constants: `fp_barrierf`, `fp_barrier`, `fp_force_evalf`, `fp_force_eval`.

## Control Flow
This header has compile-time control flow: the C preprocessor selects constants, types, and inline helper bodies when a public or internal musl header includes it. Runtime behavior exists only where inline functions or assembly macros are emitted into consuming translation units.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/aarch64` before `arch/generic`, so it overrides generic fallbacks with target ABI values. Contains inline assembly and therefore depends on compiler support for the target register names/instruction mnemonics.

## Integration Points
This file integrates with architecture-specific libc startup, syscall, threading, dynamic linker, or ABI code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. Inline assembly constraints are compiler- and register-allocation-sensitive; small edits can compile but fail at runtime on the target architecture.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
