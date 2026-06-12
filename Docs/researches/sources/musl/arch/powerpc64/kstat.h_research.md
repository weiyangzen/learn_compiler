# Research: sources/musl/arch/powerpc64/kstat.h

## Purpose
This powerpc64 header records the kernel `stat` structure layout expected by musl syscall wrappers. It is an ABI translation boundary between Linux kernel structs and libc-facing `struct stat`.

## Important APIs/Data Structures
- Struct references/definitions: `kstat`.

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
- Public or kernel-facing structure layouts must preserve padding and integer widths because applications and syscalls observe them directly.

## Additional Notes
- Structure names referenced here include `kstat`; layout-sensitive consumers should be checked before changing fields.

## Test/Build Signals
- Build signal: compile musl for `powerpc64` and ensure headers assemble under the supported compiler modes.
- ABI signal: compare structure sizes/offsets and constants against kernel headers for the target architecture.
