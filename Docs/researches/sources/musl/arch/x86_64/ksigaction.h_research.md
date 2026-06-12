# Research: sources/musl/arch/x86_64/ksigaction.h

## Purpose
This x86_64 header defines the kernel-facing sigaction shape used when musl invokes signal syscalls. It prevents public `struct sigaction` layout from leaking into the raw kernel ABI.

## Important APIs/Data Structures
- Includes: `features.h`.
- Macros/constants: `__restore`.
- Struct references/definitions: `k_sigaction`.
- Functions or prototypes: `void`, `__restore_rt`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- Direct include dependencies are `features.h`.
- It depends on the x86_64 compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `x86_64` builds; generic libc code includes this path through arch-specific include search order.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Public or kernel-facing structure layouts must preserve padding and integer widths because applications and syscalls observe them directly.

## Additional Notes
- The local scan found 1 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `void`, `__restore_rt`, which are the main review anchors.
- Structure names referenced here include `k_sigaction`; layout-sensitive consumers should be checked before changing fields.

## Test/Build Signals
- Build signal: compile musl for `x86_64` and ensure headers assemble under the supported compiler modes.
- ABI signal: compare structure sizes/offsets and constants against kernel headers for the target architecture.
