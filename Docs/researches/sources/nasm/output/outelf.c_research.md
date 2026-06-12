# Research: sources/nasm/output/outelf.c

## Purpose

`outelf.c` implements NASM's ELF-family object backends: `elf32`, `elf64`, and `elfx32`. It owns ELF section creation, symbol tables, relocations, special `WRT` relocation targets, object-file serialization, and the ELF stabs and DWARF debug formats. The file is compiled when any of `OF_ELF32`, `OF_ELF64`, or `OF_ELFX32` is enabled.

## Important APIs and Data Structures

The exported descriptors are `of_elf32`, `of_elf64`, and `of_elfx32`. Their mode-specific init and output callbacks select an `elf_format_info` describing word size, ELF header sizes, symbol size, relocation section prefix and type, machine, class, symbol writer, and relocation-table builder.

The primary object model is `struct elf_section`, declared in `outelf.h` and used here through the global `sects` array. Sections store SAA contents, length, SHT type, flags, alignment, entry size, NASM segment index, ELF section index, relocation list, and a tree of global symbols in that section.

Symbols are `struct elf_symbol` values stored in `syms`. Counts are split into locals, globals, and debug-only symbols. `bsym` maps NASM external segment numbers to global symbol numbers. `section_by_index` and `section_by_name` map NASM segment IDs and names to sections. `fwds` tracks symbols whose size expression was forward-referenced.

Relocations are `struct elf_reloc` linked-list entries attached to sections. `GLOBAL_TEMP_BASE` distinguishes temporary global-symbol placeholders from direct section-symbol references until final symbol-table indices are known.

Debug state is split between stabs line lists and DWARF file/section lists plus generated buffers for `.debug_*` and relocation sections.

## Control Flow

Mode-specific init functions populate `efmt`, then call `elf_init`. Initialization records module and directory names, creates string and section-name tables, reserves special section names, initializes hash and RAA maps, allocates special NASM segments for `..gotpc`, `..gotoff`, `..got`, `..plt`, `..sym`, `..gottpoff`, and `..tlsie`, and allocates the default `.text` segment.

`elf_section_names` handles null requests by returning the default segment and max bits. Named declarations parse attributes such as `align`, alloc/noalloc, exec/noexec, write/readonly, TLS, merge/strings, progbits/nobits/note/array types, and entry-size units. New sections use known defaults for common section names; redeclarations can raise alignment or set entry size but incompatible type/flag changes are warned and ignored.

`elf_deflabel` filters NASM special symbols, records labels into the string and symbol SAAs, classifies local/global/weak/common/absolute/undefined symbols, applies symbol type and visibility special text, evaluates symbol sizes, handles forward size fixups, marks TLS symbols, maps undefined/common globals through `bsym`, and indexes defined globals into per-section red-black trees for later global-symbol relocations.

`elf32_out`, `elf64_out`, and `elfx32_out` translate NASM output records into section bytes plus relocations. They reject initialized data in `SHT_NOBITS`, zero-fill reserves in initialized sections, emit raw data, and select architecture-specific relocation types for absolute and PC-relative outputs. Special `WRT` segments produce GOT, PLT, symbol-relative, TLS, GOTPC, and GOTOFF relocations where supported.

`elf_write` is the final object emission phase. It adds debug sections, `.shstrtab`, `.symtab`, `.strtab`, optional `.symtab_shndx`, and relocation section names. It builds the symbol table, builds relocation tables, writes the ELF header, writes section headers in the same order as names were added, generates stabs or DWARF buffers if selected, writes all section contents aligned to `SEC_FILEALIGN`, and frees temporary symbol-table stores.

Cleanup calls `elf_write`, frees user sections, relocations, hashes, arrays, strings, RAAs, and finally the selected debug format cleanup.

## Dependencies

The file depends on NASM's core output API, SAA/RAA storage, scanner and evaluator, hash tables, red-black trees, version/signature helpers, ELF constants and structures, stabs and DWARF constants, and the common declarations in `outelf.h`. It uses NASM globals such as `ofmt`, `dfmt`, `inname`, and output file handles.

## Integration Points

The ELF descriptors register short names `elf32`, `elf64`, and `elfx32`, `.o` extension, default DWARF debug formats, optional stabs formats, `elf_stdmac`, section alignment, `osabi` directive handling, and the `elf` pragma namespace for elf32/elf64.

Debug formats integrate through `dfmt->debug_output(TY_DEBUGSYMLIN, ...)` during normal output. Stabs and DWARF collect executable-section line information and later materialize their own sections and relocation records. The symbol table also allocates extra local symbols for DWARF relocation targets.

## Risks

ELF symbol and relocation indices are tightly coupled to section-header order, symbol-table order, and debug-section insertion order. Changing `add_sectname`, `elf_build_symtab`, or relocation builders can corrupt object references. The three output modes share much logic but differ in relocation encodings and addend handling; elfx32 uses ELF32 headers with x86-64 relocation semantics. Special `WRT` behavior has architecture-specific restrictions and duplicate conditional cases that require careful tests. Large section counts or symbol section indices require `.symtab_shndx` and extended header fields. Forward symbol sizes and global-symbol relocation lookup depend on pass timing and the per-section red-black tree containing suitable globals.

## Test and Build Signals

Build tests should compile each enabled ELF mode and list `elf32`, `elf64`, and `elfx32` as applicable. Object tests should inspect headers, section tables, string tables, symbol ordering, local/global/common/weak/TLS/visibility symbols, `.symtab_shndx`, relocations for all supported widths, PC-relative relocations, GOT/PLT/GOTOFF/GOTPC/TLS `WRT` forms, `osabi`, section attributes, merge/string entry sizes, and SHT_NOBITS behavior. Debug tests should assemble with DWARF and stabs and verify emitted debug sections, line records, relocation targets, and cleanup behavior for empty and multi-section inputs.
