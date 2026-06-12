# Research: sources/uclibc-ng/ldso/ldso/c6x/elfinterp.c

## Purpose
Implements TI C6X DSBT relocation interpretation, lazy PLT resolution, and post-relocation cache synchronization.

## Important APIs/Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `_dl_parse_relocation_information`, `and _dl_parse_copy_information. Uses struct elf32_dsbt_loadmap`, `struct symbol_ref`, `DSBT indices`, `ELF_RELOC`, `and relocation types such as R_C6000_ABS32`, `R_C6000_JUMP_SLOT`, `R_C6000_DSBT_INDEX`, `R_C6000_ABS_L16`, `R_C6000_ABS_H16`, `R_C6000_PCR_S21`, `and R_C6000_COPY`.

## Control Flow
Lazy resolution finds the PLT symbol, patches the GOT slot, and returns the target address. Eager relocation resolves symbols, computes addends, patches absolute/data/instruction fields, handles DSBT index insertion, optionally copies data for `R_C6000_COPY`, and flushes the first two mapped segments through `__c6x_cache_sync`.

## Dependencies
Depends on DSBT load-address macros, `_dl_find_hash`, debug helpers, and `__c6x_cache_sync` from startup assembly.

## Integration Points
Called by the common `_dl_fixup` path. The C6X resolver is reached from `resolve.S` when lazy PLT entries fire.

## Risks
Instruction bitfield relocation is sensitive to opcode encoding. Cache sync assumes code/data needing synchronization are in the first two load-map segments.

## Test/Build Signals
Runtime tests should cover lazy calls, DSBT index relocations, absolute high/low instruction patches, and execution of relocated code after cache sync.
