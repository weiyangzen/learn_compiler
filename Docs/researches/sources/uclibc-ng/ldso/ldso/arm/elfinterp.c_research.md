# Research: sources/uclibc-ng/ldso/ldso/arm/elfinterp.c

## Purpose
Implements ARM ELF relocation interpretation, lazy resolver support, and FDPIC function descriptor relocation.

## Important APIs/Data Structures
Defines `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. Handles relocations including R_ARM_ABS32`, `R_ARM_PC24`, `R_ARM_GLOB_DAT`, `R_ARM_JUMP_SLOT`, `R_ARM_RELATIVE`, `R_ARM_COPY`, `FDPIC R_ARM_FUNCDESC*`, `and TLS relocations R_ARM_TLS_DTPMOD32`, `R_ARM_TLS_DTPOFF32`, `and R_ARM_TLS_TPOFF32`.

## Control Flow
Lazy resolver maps PLT/GOT state to a relocation entry, resolves the symbol, patches the GOT or FDPIC function descriptor, and returns the target. Full relocation parsing walks the relocation table, resolves local/global/weak symbols, applies relocation-specific writes or copies, and accumulates unresolved-symbol errors.

## Dependencies
Depends on `ldso.h`, `_dl_find_hash`, `_dl_loaded_modules`, `ARM relocation constants`, `FDPIC helper _dl_funcdesc_for`, `TLS static allocation macros`, `debug/prelink helpers`, `and optional crtreloc.c` when not in libdl.

## Integration Points
This is the ARM architecture implementation behind generic relocation entry points and works with `resolve.S`, `dl-startup.h`, `and dl-sysdep.h`.

## Risks
Non-PIC shared libraries producing `R_ARM_PC24` are rejected. FDPIC and non-FDPIC resolver paths differ substantially; symbol address and GOT value handling must match the ABI. TLS relocation needs correct module tracking.

## Test/Build Signals
ARM runtime tests should cover lazy and eager binding, weak undefined symbols, copy relocations, TLS variables, FDPIC function descriptors, and non-PIC rejection diagnostics.
