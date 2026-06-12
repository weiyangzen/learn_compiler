# Research: sources/uclibc-ng/ldso/ldso/mips/dl-startup.h

## Purpose
Defines MIPS dynamic-loader startup assembly and bootstrap relocation support for multiple MIPS ABIs.

## Important APIs and Data Structures
Important definitions include the startup assembly, `GET_ARGV`, ABI-dependent pointer instructions, and `PERFORM_BOOTSTRAP_RELOC`. It operates on `ELF_RELOC`, relocation addresses, symbol values, GOT state, and load addresses.

## Control Flow
The startup code establishes the MIPS global pointer context, calls `_dl_start`, and transfers to `_dl_start_user`. Bootstrap relocation applies the limited relocation forms needed to relocate ldso before normal C calls and exits on unsupported types.

## Dependencies
Depends on `<sgidefs.h>`, MIPS ABI macros, assembler syntax for O32/N32/N64 variants, relocation constants, and the generic startup code.

## Integration Points
Included by `dl-startup.c` in MIPS builds and paired with MIPS sysdep GOT helpers and resolver assembly.

## Risks
MIPS `$gp` setup is central to every global-data access. ABI mismatches between O32/N32/N64 paths can produce crashes before diagnostics. Bootstrap relocation support must match the relocations emitted for ldso itself.

## Test and Build Signals
Build for each supported MIPS ABI and run a dynamic executable. Signals include correct `_DYNAMIC` access, GOT use, argv handoff, and transition to user code.
