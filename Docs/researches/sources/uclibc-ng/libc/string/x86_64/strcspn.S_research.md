# Research: sources/uclibc-ng/libc/string/x86_64/strcspn.S

## Purpose
implements architecture-specific reject-set span computation.

## Important APIs/Data Structures
- Assembler-visible labels and aliases detected in this file: `strcspn`.
- Key macros/constants defined here include: `STRPBRK_P`.
- Direct include/build inputs visible in the file: `_glibc_inc.h`.

## Control Flow
- uses nested membership tests against the accept or reject set to decide where the initial segment ends
- Hidden-symbol annotations allow libc-internal references to bind directly while keeping the public ABI symbol available.

## Dependencies
- Direct includes or make includes: `_glibc_inc.h`.
- Assembly depends on the target assembler, calling convention, and macros included through the local sysdep/string assembly headers.

## Integration Points
- Participates in x86_64 string routine selection where assembly objects can override generic C implementations for performance.

## Risks
- Pointer arguments generally follow C library preconditions; null or undersized caller buffers remain undefined behavior and are not locally guarded.
- Bounded variants must preserve exact terminator, padding, and return-length semantics because callers use those edge cases for truncation detection.
- Assembly code is tightly coupled to the target ABI, register save rules, relocation model, and assembler macro definitions.
- Small instruction-order changes can break overlap behavior, errno signaling, unwinding, or startup sequencing without producing compile-time errors.

## Test/Build Signals
- Build signal: assemble and link this object for the target architecture with the uClibc-ng assembler macro environment enabled.
- Test signal: compare behavior with the generic C routine on aligned, unaligned, zero-length, boundary, and overlap cases where the API permits overlap.

