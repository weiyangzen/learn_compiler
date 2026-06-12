# Research: sources/musl/arch/powerpc64/bits/hwcap.h

## Purpose
This powerpc64 bits header contributes architecture-specific definitions for `hwcap` to musl public headers. Its purpose is to pin constants, register layouts, structure sizes, or feature masks to the Linux ABI for powerpc64.

## Important APIs/Data Structures
- Macros/constants: `PPC_FEATURE_32`, `PPC_FEATURE_64`, `PPC_FEATURE_601_INSTR`, `PPC_FEATURE_HAS_ALTIVEC`, `PPC_FEATURE_HAS_FPU`, `PPC_FEATURE_HAS_MMU`, `PPC_FEATURE_HAS_4xxMAC`, `PPC_FEATURE_UNIFIED_CACHE`, `PPC_FEATURE_HAS_SPE`, `PPC_FEATURE_HAS_EFP_SINGLE`, `PPC_FEATURE_HAS_EFP_DOUBLE`, `PPC_FEATURE_NO_TB`, `PPC_FEATURE_POWER4`, `PPC_FEATURE_POWER5`, `PPC_FEATURE_POWER5_PLUS`, `PPC_FEATURE_CELL`, `PPC_FEATURE_BOOKE`, `PPC_FEATURE_SMT`; plus 25 more..

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the powerpc64 compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `powerpc64` builds; generic libc code includes this path through arch-specific include search order.
- Public headers include this bits file to expose ABI-correct constants without duplicating per-arch definitions in generic headers.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Public or kernel-facing structure layouts must preserve padding and integer widths because applications and syscalls observe them directly.

## Additional Notes
- The local scan found 43 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.

## Test/Build Signals
- Build signal: compile musl for `powerpc64` and ensure headers assemble under the supported compiler modes.
- ABI signal: compare structure sizes/offsets and constants against kernel headers for the target architecture.
