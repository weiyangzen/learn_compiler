# Research: sources/uclibc-ng/libc/string/xtensa/strncpy.S

## Purpose
implements architecture-specific bounded string copy.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `strncpy`, `__strncpy_aux`, `.Lsrc1mod2`, `.Lsrc2mod4`, `.Lret`, `.Lsrcaligned`, `.Lfill`, `.Lfillaligned`, `.Lfillcleanup`, `.Lfill1mod2`, `.Lfill2mod4`, `.Laligned`, `.Lz0`, `.Lz1`, `.Lz2`, `.Ldstunaligned`.
- Key macros/constants defined here include: `MASK0`, `MASK1`, `MASK2`, `MASK3`, `LITERAL_POSITION`.
- Direct include/build inputs visible in the file: `sysdep.h`, `bits/xtensa-config.h`.

## Control Flow
- copies from source to destination in sequence, with bounded variants applying their size limit and any required terminator padding
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `sysdep.h`, `bits/xtensa-config.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Participates in Xtensa string routine selection where architecture assembly provides optimized libc entry points.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.
- Bounded variants must preserve exact terminator, padding, and return-length semantics because callers use those edge cases for truncation detection.
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

