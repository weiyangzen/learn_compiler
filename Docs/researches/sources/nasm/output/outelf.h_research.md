# Research: sources/nasm/output/outelf.h

## Purpose

`outelf.h` defines private shared structures and constants for NASM's ELF output implementation and ELF debug-section support. It is not a generic ELF API; it is the internal contract used by `outelf.c` and debug-generation logic.

## Important APIs and Data Structures

`GLOBAL_TEMP_BASE` marks temporary relocation symbol numbers that refer to global symbols before final symbol-table offsets are known. `SEC_FILEALIGN` defines the file alignment used when laying out emitted sections.

`TY_DEBUGSYMLIN` is an internal debug-output event code used to pass section and line-position information from the ELF output path into stabs or DWARF collection.

The `sec_stab`, `sec_stabstr`, and `sec_rel_stab` macros define debug-section indices relative to `sec_debug` for stabs. The `sec_debug_*` and `sec_rela_debug_*` macros do the same for DWARF sections.

`struct stabentry` is the packed stabs logical record shape written by the `WRITE_STAB` macro.

`struct elf_reloc` stores one pending relocation: next pointer, section-relative address, symbol index or placeholder, addend/offset, and relocation type.

`struct elf_symbol` stores an ELF symbol plus NASM bookkeeping: red-black tree node keyed by value, string-table position, section index, ELF type/bind info, visibility, size, global number, forward-size list link, and temporary copied name.

`struct elf_section` stores an output section: SAA data, length and size, relocation count, NASM segment index, ELF section index, SHT type, alignment, flags, pass-tracking marker, entry size, name, relocation-table SAA, pending relocation list, and red-black tree of globals in the section.

## Control Flow

This header has no executable control flow. Its constants determine how `outelf.c` orders debug sections, writes stabs records, distinguishes temporary global-symbol references, and aligns object sections. Its structures are populated during ELF initialization, section declaration, symbol definition, output-record handling, relocation construction, symbol-table building, and final writing.

## Dependencies

The header depends on `elf.h` for ELF constants and primitive record definitions, `rbtree.h` for symbol ordering and lookup, and `saa.h` for section and relocation byte storage. It declares `elf_osabi` and `elf_abiver`, which are defined by `outelf.c` and affected by the `osabi` directive.

## Integration Points

`outelf.c` uses every structure in this header. Debug generation uses `TY_DEBUGSYMLIN`, debug section-number macros, `struct stabentry`, and `WRITE_STAB`. Relocation builders and symbol-table construction depend on the exact fields of `struct elf_reloc`, `struct elf_symbol`, and `struct elf_section`.

The header also bridges NASM's internal segment model to ELF by storing both NASM section indices and final ELF section indices in `struct elf_section`.

## Risks

Changing section-number macros can desynchronize `elf_write` from debug-section generation. Changing `GLOBAL_TEMP_BASE` risks colliding with real section or symbol indices if the conversion logic is not updated. Structure field type changes can silently truncate large offsets, sizes, or section counts. `WRITE_STAB` assumes little-endian writer macros and the stabs field order.

## Test and Build Signals

Build signals are compile-time: all ELF modes should include this header cleanly with `OF_ELF32`, `OF_ELF64`, and `OF_ELFX32`. Behavioral tests are indirect and should inspect ELF symbol tables, relocation tables, extended section-index handling, stabs records, and DWARF section ordering. Tests that create many sections or globals are useful for validating temporary global symbols and `.symtab_shndx` behavior.
