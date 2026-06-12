# Research: sources/uclibc-ng/libc/string/xtensa/strcmp.S

## Purpose
implements architecture-specific lexicographic string comparison.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `strcmp`, `strcoll`, `.Lunaligned`, `.Lnextbyte`, `.Lretdiff`, `.Laligned`, `.Laligned_done`, `.Lprobeq2`, `.Lnextword`, `.Lfirstword`, `.Lprobeq`, `.Lnextword2`, `.Lfirstword2`, `.Leq`, `.Lwne2`, `.Lposreturn`.
- Key macros/constants defined here include: `MASK0`, `MASK1`, `MASK2`, `MASK3`, `MASK4`.
- Direct include/build inputs visible in the file: `sysdep.h`, `bits/xtensa-config.h`, `features.h`.

## Control Flow
- compares elements in order, stops on a mismatch, a terminator, or the configured bound, and returns the signed ordering result expected by libc callers
- After the main implementation, alias macros expose compatibility or public symbol names without duplicating the function body.
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `sysdep.h`, `bits/xtensa-config.h`, `features.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Participates in Xtensa string routine selection where architecture assembly provides optimized libc entry points.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

