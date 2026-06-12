# Research: sources/musl/arch/aarch64/atomic_arch.h

## Purpose
This 82-line musl header for the `aarch64` port, provides architecture-specific atomic primitives and memory barriers used by musl internals before the generic atomics layer can expose portable operations. It belongs to the musl architecture internals surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- `a_ll`
- `a_sc`
- `a_barrier`
- `a_cas`
- `a_sc_p`
- `a_ctz_64`
- `a_clz_64`
- `a_ll`
- `a_sc`
- `a_barrier`
- `a_cas`
- `a_ll_p`
- `a_sc_p`
- `a_cas_p`
- `a_ctz_64`
- `a_clz_64`
- No named structs or typedefs are declared in this file.

Key extracted surface: inline functions: `a_ll`, `a_sc`, `a_barrier`, `a_cas`, `a_sc_p`, `a_ctz_64`, `a_clz_64`; macros/constants: `a_ll`, `a_sc`, `a_barrier`, `a_cas`, `a_ll_p`, `a_sc_p`, `a_cas_p`, `a_ctz_64`, `a_clz_64`.

## Control Flow
Atomic helpers form small retry or barrier sequences around architecture instructions; callers in generic atomics and pthread code rely on their ordering semantics rather than on external control flow.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/aarch64` before `arch/generic`, so it overrides generic fallbacks with target ABI values. Contains inline assembly and therefore depends on compiler support for the target register names/instruction mnemonics.

## Integration Points
This file integrates with architecture-specific libc startup, syscall, threading, dynamic linker, or ABI code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. Inline assembly constraints are compiler- and register-allocation-sensitive; small edits can compile but fail at runtime on the target architecture.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Runtime signal: pthread, lock, and atomic stress tests must pass under contention on the target.
