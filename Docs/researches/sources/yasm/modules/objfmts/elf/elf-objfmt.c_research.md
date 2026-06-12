# Research: sources/yasm/modules/objfmts/elf/elf-objfmt.c

## Purpose
This file is the high-level Yasm object-format backend for ELF. It creates ELF object-format state, interprets ELF section and symbol directives, builds the ELF symbol table, emits sections and relocations, appends string/symbol/section-header tables, and registers `elf`, `elf32`, `elf64`, and `elfx32` modules.

## Important APIs/Data Structures
`yasm_objfmt_elf` stores the base object-format structure, ELF symbol table, section-name string table, symbol string table, `.file` string entry, and `..sym` special symbol. `elf_objfmt_output_info` carries output state across section and bytecode traversals. `build_symtab_info` drives symbol-table construction. Important callbacks include create variants, `elf_objfmt_output()`, `elf_objfmt_destroy()`, `elf_objfmt_init_new_section()`, `elf_objfmt_add_default_section()`, `elf_objfmt_section_switch()`, and `elf_objfmt_get_special_sym()`.

## Control Flow
Creation selects an ELF machine handler, initializes string/symbol tables, creates `.file`, and defines `..sym`. Output reserves ELF header space, traverses the Yasm symbol table to build ELF symbols, emits each section and its relocation records, appends `.shstrtab`, `.strtab`, and `.symtab`, writes section headers, then seeks back to write the ELF header. Bytecode output delegates values to `elf_objfmt_output_value()`, which decides whether an expression is directly encodable or needs an ELF relocation.

## Dependencies
The file depends on `libyasm.h`, `elf.h`, and `elf-machine.h`. It uses helpers from `elf.c` for string tables, symbol tables, section headers, relocation records, special symbols, and machine-specific header writing.

## Integration Points
The module descriptors expose debug-format keywords `null`, `stabs`, and `dwarf2`, GAS/NASM directives `.type`, `.size`, `.weak`, `.ident`, and NASM standard macros. Section declarations map Yasm/GAS attributes to ELF flags and types. Relocation creation integrates with machine-specific handlers through `elf_reloc_entry_create()` and `elf_handle_reloc_addend()`.

## Risks
The output path assumes section indices for `.shstrtab`, `.strtab`, and `.symtab` are fixed at 1, 2, and 3 before user sections. Relocation expressions with segment, section-relative, right-shifted, or too-complex absolute terms are rejected. Local symbol relocation is rewritten to section symbols in some cases, so section data must exist before output. Existing comments note fragile use of labels with NULL bytecodes for `.file`, `..sym`, and special symbols.

## Test/Build Signals
`Makefile.inc` includes this file in the ELF module build and pulls the ELF test suite. Test signals include byte-for-byte ELF outputs, relocation cases, section flags/alignments, symbol type/size/visibility directives, `.ident` output, and AMD64 GOT/PLT/TLS relocation tests.
