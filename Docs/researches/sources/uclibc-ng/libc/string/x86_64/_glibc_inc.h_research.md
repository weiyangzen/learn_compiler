# Research: sources/uclibc-ng/libc/string/x86_64/_glibc_inc.h

## Purpose
provides a compatibility include shim for importing selected glibc-derived x86_64 string assembly support macros into uClibc-ng.

## Important APIs/Data Structures
- Key macros/constants defined here include: `ENTRY(sym)`, `BP_SYM(sym)`, `L(sym)`, `LOC(sym)`, `END(sym)`.
- Direct include/build inputs visible in the file: `features.h`, `bits/wordsize.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture

## Dependencies
- Direct includes or make includes: `features.h`, `bits/wordsize.h`.
- Local code calls or references helper APIs such as `ENTRY`, `BP_SYM`, `L`, `LOC`, `END`.

## Integration Points
- Participates in x86_64 string routine selection where assembly objects can override generic C implementations for performance.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

