# Research: sources/uclibc-ng/ldso/ldso/c6x/dl-sysdep.h

## Purpose
Defines C6X DSBT loader integration: relocation model, GOT setup, load-address macros, dynamic tag extraction, and symbol type classification.

## Important APIs/Data Structures
Defines `ELF_USES_RELOCA`, `ELF_MACHINE_PLTREL_OVERLAP`, `INIT_GOT`, `MAGIC1`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `DL_LOADADDR_TYPE`, `DL_RELOC_ADDR`, `DL_INIT_LOADADDR_*`, `DL_BOOT_COMPUTE_*`, `elf_machine_type_class`, `and ARCH_DYNAMIC_INFO. Tracks DT_C6000_DSBT_BASE`, `DT_C6000_DSBT_SIZE`, `and DT_C6000_DSBT_INDEX`.

## Control Flow
Loader setup validates boot load maps, initializes DSBT load maps for new DSOs, installs resolver/module pointers into GOT entries, and records DSBT metadata while parsing dynamic sections.

## Dependencies
Depends on `<bits/elf-dsbt.h>`, `DSBT load map helpers`, `__reloc_pointer`, `_dl_linux_resolve`, and architecture dynamic tags.

## Integration Points
Specializes common loader files for DSBT address relocation and DSBT table management in `dl-elf.c`.

## Risks
The comments note toolchains accessing strings via unrelocated GOT entries, requiring early pointer relocation. Invalid load map versions or too few segments abort startup.

## Test/Build Signals
Build requires C6000 ELF relocation/dynamic constants. Runtime signals include correct DSBT index assignment, PLT resolver installation, and rejection of invalid boot load maps.
