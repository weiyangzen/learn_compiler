# Research: sources/musl/arch/x86_64/reloc.h

## Purpose
This x86_64 relocation header names ELF relocation types and dynamic-loader knobs for musl on this ABI. The dynamic linker consumes these constants when relocating libc, executables, and shared objects.

## Important APIs/Data Structures
- Macros/constants: `LDSO_ARCH`, `REL_SYMBOLIC`, `REL_OFFSET32`, `REL_GOT`, `REL_PLT`, `REL_RELATIVE`, `REL_COPY`, `REL_DTPMOD`, `REL_DTPOFF`, `REL_TPOFF`, `REL_TLSDESC`, `CRTJMP`, `GETFUNCSYM`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the x86_64 compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `x86_64` builds; generic libc code includes this path through arch-specific include search order.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.

## Additional Notes
- The local scan found 13 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.

## Test/Build Signals
- Build signal: compile musl for `x86_64` and ensure headers assemble under the supported compiler modes.
- Runtime signal: architecture-specific libc smoke tests should cover consumers of these definitions.
