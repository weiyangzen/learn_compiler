# Research: sources/uclibc-ng/ldso/ldso/avr32/elfinterp.c

## Purpose
Implements the AVR32 dynamic loader relocation interpreter. It parses AVR32 `Elf32_Rela` relocation records and applies eager relocations for loaded objects; lazy binding is intentionally stubbed because AVR32 does not currently use it here.

## Important APIs/Data Structures
Key entry points are `_dl_linux_resolver`, `_dl_parse_relocation_information`, `and _dl_parse_lazy_relocation_information. Internal helpers are _dl_parse and _dl_do_reloc. The code uses struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, `ElfW(Rela)`, `ElfW(Sym)`, `struct symbol_ref`, `dynamic_info`, `DT_SYMTAB`, `DT_STRTAB`, `and DT_RELOC_TABLE_*`.

## Control Flow
The generic loader calls `_dl_parse_relocation_information`, `which delegates to _dl_parse. _dl_parse walks each relocation`, `emits optional debug traces`, `and calls _dl_do_reloc. _dl_do_reloc resolves nonzero symbols through _dl_find_hash`, `allows unresolved weak symbols`, `and handles R_AVR32_NONE`, `R_AVR32_GLOB_DAT`, `R_AVR32_JMP_SLOT`, `and R_AVR32_RELATIVE`.

## Dependencies
Depends on loader globals and helpers from `ldso.h`, `including _dl_find_hash`, `_dl_dprintf`, `_dl_exit`, `debug macros`, `elf_machine_type_class`, and relocation extraction macros.

## Integration Points
This file is the AVR32 implementation behind the common `_dl_fixup` relocation pass. `resolve.S` can call `_dl_linux_resolver`, but the resolver returns zero because lazy relocation support is disabled.

## Risks
Unsupported relocation types return `-1` and terminate through the parser. The disabled lazy resolver path means any toolchain/runtime expectation of AVR32 lazy PLT binding would fail.

## Test/Build Signals
Build coverage requires AVR32 relocation constants and `ELF_USES_RELOCA compatibility. Runtime signals are successful loading of AVR32 DSOs using GLOB_DAT`, `JMP_SLOT`, `and RELATIVE`, plus failure diagnostics for unsupported relocation records.
