# Research: sources/musl/arch/sh/crt_arch.h

## Purpose
This sh header provides the architecture-specific `_start` assembly fragment or entry macro that hands initial process state to musl's common C startup path. It bridges the kernel/loader entry ABI to `__libc_start_main` setup code.

## Important APIs/Data Structures
- Includes: `fdpic_crt.h`.
- Functions or prototypes: `__asm__`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- Direct include dependencies are `fdpic_crt.h`.
- It depends on the sh compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `sh` builds; generic libc code includes this path through arch-specific include search order.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Inline assembly constraints are fragile across compiler versions and optimization levels; clobber lists and memory barriers must stay exact.

## Additional Notes
- The local scan found callable/prototype names such as `__asm__`, which are the main review anchors.
- Assembly-facing tokens include `const`.

## Test/Build Signals
- Build signal: compile musl for `sh` and ensure headers assemble under the supported compiler modes.
- Runtime signal: a minimal program reaching `main`, constructors, destructors, and exit validates startup handoff.
