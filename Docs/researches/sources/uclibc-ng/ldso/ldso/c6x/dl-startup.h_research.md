# Research: sources/uclibc-ng/ldso/ldso/c6x/dl-startup.h

## Purpose
Defines TI C6X DSBT startup assembly, bootstrap relocation macros, argument discovery, and cache sync support for the dynamic linker.

## Important APIs/Data Structures
Defines `DL_START`, `_start`, `GET_ARGV`, `PERFORM_BOOTSTRAP_RELOC`, `and __c6x_cache_sync. Uses C6X registers`, `struct elf32_dsbt_loadmap`, `dynamic tags such as DT_C6000_DSBT_BASE`, `and relocations R_C6000_ABS_L16`, `R_C6000_ABS_H16`, `and R_C6000_ABS32`.

## Control Flow
The assembly scans the interpreter dynamic section to find the DSBT base, relocates it through the load map, stores the interpreter DSBT pointer, calls `_dl_start`, then jumps to the returned application entry with `_dl_fini` prepared. Bootstrap relocation patches split low/high instruction fields or absolute words.

## Dependencies
Depends on the C6X Linux startup ABI: executable load map in `B4`, interpreter load map in `A6`, dynamic section in `B6`, and DSBT register conventions.

## Integration Points
Included by `dl-startup.c`; its `__c6x_cache_sync` is called by C6X relocation code after patching instructions.

## Risks
Instruction-field bit masks must match C6X encoding. Startup assumes the load map has enough valid segment records to relocate the DSBT base.

## Test/Build Signals
Assembler support for C6X syntax and DSBT relocations is required. Runtime checks include valid startup into a DSBT executable and correct instruction cache visibility after relocation.
