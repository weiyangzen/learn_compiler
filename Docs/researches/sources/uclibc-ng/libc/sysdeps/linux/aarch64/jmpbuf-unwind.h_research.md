# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/jmpbuf-unwind.h

## Purpose
defines helpers for unwinding through saved jump-buffer state.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_JMPBUF_UNWINDS(jmpbuf`, `address`, `demangle)`, `_JMPBUF_CFA_UNWINDS_ADJ(jmpbuf`, `context`, `adj)`, `_JMPBUF_UNWINDS_ADJ(_jmpbuf`, `_address`, `_adj)`.
- Direct include/build inputs visible in the file: `setjmp.h`, `jmpbuf-offsets.h`, `stdint.h`, `unwind.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture

## Dependencies
- Direct includes or make includes: `setjmp.h`, `jmpbuf-offsets.h`, `stdint.h`, `unwind.h`.
- Local code calls or references helper APIs such as `_JMPBUF_UNWINDS`, `demangle`, `_JMPBUF_CFA_UNWINDS_ADJ`, `_JMPBUF_UNWINDS_ADJ`, `_Unwind_GetCFA`, `_jmpbuf_sp`.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

