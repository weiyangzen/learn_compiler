# Research: sources/uclibc-ng/libc/string/x86_64/mempcpy.S

## Purpose
implements memory copy with a return value pointing just past the copied range.

## Important APIs/Data Structures
- Key macros/constants defined here include: `memcpy`, `__memcpy_chk`.
- Direct include/build inputs visible in the file: `memcpy.S`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `memcpy.S`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Participates in x86_64 string routine selection where assembly objects can override generic C implementations for performance.

## Risks
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

