# Research: sources/uclibc-ng/ldso/ldso/cris/elfinterp.c

## Purpose
Implements CRIS ELF relocation interpretation and lazy PLT resolution.

## Important APIs/Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. Uses struct elf_resolve`, `struct r_scope_elem`, `ELF_RELOC`, `ElfW(Sym)`, `struct symbol_ref`, and CRIS relocation types.

## Control Flow
Lazy resolution indexes into `DT_JMPREL`, `finds the symbol`, `patches the GOT/jump slot at loadaddr + r_offset`, `and returns the target. Eager relocation resolves local or external symbols`, `adds Rela addends`, `and handles R_CRIS_GLOB_DAT`, `R_CRIS_JUMP_SLOT`, `R_CRIS_32`, `R_CRIS_COPY`, `and R_CRIS_RELATIVE. Lazy relocation pre-adds the object load address for R_CRIS_JUMP_SLOT`.

## Dependencies
Depends on `_dl_find_hash`, `debug hooks`, `elf_machine_type_class`, `_dl_memcpy`, `and _dl_exit`.

## Integration Points
The common `_dl_fixup` path calls the parse functions. `resolve.S` calls `_dl_linux_resolver` from unresolved PLT entries.

## Risks
Copy relocations copy from the resolved symbol address without extra size validation. Unsupported relocation types terminate or return errors to the caller depending on path.

## Test/Build Signals
Runtime validation should cover eager relocations, lazy PLT calls, copy relocations, and unresolved weak symbols.
