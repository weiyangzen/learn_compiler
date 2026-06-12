# Research: sources/uclibc-ng/ldso/ldso/arc/elfinterp.c

## Purpose
Implements ARC ELF relocation processing and lazy PLT resolution.

## Important APIs/Data Structures
Defines `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. Handles relocation types R_ARC_NONE`, `R_ARC_32`, `R_ARC_PC32`, `R_ARC_GLOB_DAT`, `R_ARC_JMP_SLOT`, `R_ARC_COPY`, `and TLS relocations R_ARC_TLS_DTPMOD`, `R_ARC_TLS_DTPOFF`, `and R_ARC_TLS_TPOFF`.

## Control Flow
Lazy resolver computes a PLT index from the caller PLT PC and `ARC_PLT_SIZE`, finds the matching `.rela.plt` entry, resolves the symbol, patches the GOT, and returns the target. Full parse iterates relocation entries, chooses lazy or immediate handler, and reports unsupported or unresolved cases.

## Dependencies
Depends on `ldso.h`, `_dl_find_hash`, `_dl_loaded_modules`, ARC relocation constants, TLS helpers, and debug macros.

## Integration Points
Used as the ARC architecture interpreter selected by the loader build. It works with `resolve.S` and `dl-sysdep.h` GOT initialization.

## Risks
PLT index calculation depends on ARC PLT entry size and two dummy PLTs. The lazy parser skips work for zero load address, which assumes dynamic executable addressing semantics.

## Test/Build Signals
ARC runtime tests should cover external function calls before/after GOT patching, bind-now relocation, weak undefined symbols, copy relocations, and TLS access from DSOs.
