# Research: sources/uclibc-ng/ldso/ldso/cris/dl-startup.h

## Purpose
Defines CRIS architecture startup assembly and bootstrap relocation handling for `dl-startup.c`.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `and inline PERFORM_BOOTSTRAP_RELOC. Handles R_CRIS_GLOB_DAT`, `R_CRIS_JUMP_SLOT`, `R_CRIS_32`, `R_CRIS_16_PCREL`, `R_CRIS_32_PCREL`, `R_CRIS_NONE`, `and R_CRIS_RELATIVE`.

## Control Flow
The `_start` stub passes the initial stack pointer to `_dl_start`, clears the saved return pointer, and jumps to the returned user entry. The bootstrap relocation helper patches absolute, PC-relative, and relative records before normal function calls are safe.

## Dependencies
Depends on CRIS v10/v32 assembly differences, `_dl_start`, `_dl_exit`, and relocation macros from ELF headers.

## Integration Points
Included by the generic loader startup file. `NO_FUNCS_BEFORE_BOOTSTRAP` forces dynamic-section parsing to use inline bootstrap-safe code.

## Risks
The `R_CRIS_16_PCREL` case writes through a cast based on `*reloc_addr`; that relies on the relocation address representation expected by the port. Unsupported bootstrap relocations abort immediately.

## Test/Build Signals
Build validates CRIS assembly variants and relocation constants. Runtime validation includes startup on both CRIS variants and successful self-relocation before entering generic loader code.
