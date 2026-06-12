# Research: sources/uclibc-ng/libc/string/xtensa/memcpy.S

## Purpose
implements an architecture-specific memory copy routine for the selected target.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `memcpy`, `__memcpy_aux`, `.Lbytecopy`, `.Ldst1mod2`, `.Ldst2mod4`, `.Ldstaligned`, `.Ldone`, `.Lsrcunaligned`.
- Key macros/constants defined here include: `UNALIGNED_ADDRESSES_CHECKED`, `LITERAL_POSITION`.
- Direct include/build inputs visible in the file: `sysdep.h`, `bits/xtensa-config.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `sysdep.h`, `bits/xtensa-config.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Participates in Xtensa string routine selection where architecture assembly provides optimized libc entry points.

## Risks
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

