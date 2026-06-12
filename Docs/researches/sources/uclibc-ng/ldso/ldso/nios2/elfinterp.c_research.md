# Research: sources/uclibc-ng/ldso/ldso/nios2/elfinterp.c

## Purpose
Implements Nios II relocation handling and lazy PLT binding for ldso.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It uses struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF symbols, and relocation entries.

## Control Flow
Lazy binding resolves `DT_JMPREL entries through _dl_find_hash and patches the target GOT/PLT slot. Eager relocation handles R_NIOS2_NONE`, `R_NIOS2_BFD_RELOC_32`, `R_NIOS2_GLOB_DAT`, `R_NIOS2_JUMP_SLOT`, `R_NIOS2_RELATIVE`, `and R_NIOS2_COPY; lazy relocation handles R_NIOS2_JUMP_SLOT`.

## Dependencies
Depends on `ldso.h`, `Nios II relocation constants`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, and debug globals.

## Integration Points
Called by generic relocation phases and by `nios2/resolve.S` during first-call lazy binding.

## Risks
Nios II GP/GOT assumptions must align with startup and resolver assembly. Unsupported relocation types abort load-time processing.

## Test and Build Signals
Run Nios II DSOs with external calls, shared global data, relative relocations, and COPY relocations. Compare lazy and eager binding modes.
