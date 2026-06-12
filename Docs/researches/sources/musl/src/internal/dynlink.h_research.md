# Research: sources/musl/src/internal/dynlink.h

## Purpose
Defines dynamic linker data structures, symbol lookup contracts, and relocation-related interfaces shared with loader code.

## Important APIs/Data Structures
This header exposes macros, declarations, and shared structures used by sibling sources. Visible macros include `_INTERNAL_RELOC_H`, `R_TYPE(x)`, `R_SYM(x)`, `R_INFO`, `FDPIC_CONSTDISP_FLAG`, `DL_FDPIC`, `DL_NOMMU_SUPPORT`, `TLSDESC_BACKWARDS`, `IS_RELATIVE(x,s)`, `NEED_MIPS_GOT_RELOCS`, `DT_DEBUG_INDIRECT`, `DT_DEBUG_INDIRECT_REL`, `AUX_CNT`, `DYN_CNT`; visible declarations include `Ehdr`, `Phdr`, `Sym`, `segs`, `__malloc_replaced`, `__aligned_alloc_replaced`. The file has 122 source lines, so its build footprint is medium within this subset.

## Control Flow
There is no standalone runtime control flow; the header contributes compile-time tables, macros, types, or declarations. Consumers include it and execute the table lookups or helper macros in their own control paths. Visible dependency hooks include `malloc`.

## Dependencies
Direct includes: `features.h`, `elf.h`, `stdint.h`, `stddef.h`, `stdarg.h`, `reloc.h`.

## Integration Points
Used by multiple libc subsystems as private infrastructure; consumers rely on hidden symbols, inline helpers, or shared structure layout rather than public ABI exposure. The report is based only on this assigned source file's visible implementation and include list.

## Risks
The main risk is ABI drift: small changes to exported names, hidden declarations, constants, or errno behavior can affect many libc callers.

## Test/Build Signals
Build all dependent libc objects and run subsystem tests that exercise these private helpers through public APIs. Header changes should be validated by compiling every listed consumer that includes it directly or indirectly.
