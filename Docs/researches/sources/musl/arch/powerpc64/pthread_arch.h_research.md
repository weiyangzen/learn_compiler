# Research: sources/musl/arch/powerpc64/pthread_arch.h

## Purpose
This powerpc64 header exposes thread-pointer access and TLS layout constants needed by musl pthread and errno/TSD code. It is deliberately small because generic pthread logic relies on these helpers being inline and ABI-accurate.

## Important APIs/Data Structures
- Macros/constants: `TLS_ABOVE_TP`, `GAP_ABOVE_TP`, `TP_OFFSET`, `DTP_OFFSET`, `MC_PC`.
- Functions or prototypes: `__get_tp`, `__asm__`.
- Assembly symbol aliases: `r13`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the powerpc64 compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `powerpc64` builds; generic libc code includes this path through arch-specific include search order.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.

## Additional Notes
- The local scan found 5 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `__get_tp`, `__asm__`, which are the main review anchors.
- Assembly-facing tokens include `r13`, `static`, `register`, `return`.

## Test/Build Signals
- Build signal: compile musl for `powerpc64` and ensure headers assemble under the supported compiler modes.
- Runtime signal: architecture-specific libc smoke tests should cover consumers of these definitions.
