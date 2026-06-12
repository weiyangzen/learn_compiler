# Research: sources/yasm/modules/objfmts/elf/elf-machine.h

## Purpose
This header defines the machine-specific interface used by the generic ELF object-format code. It separates architecture-neutral ELF table management from per-machine serialization, relocation mapping, and special-symbol semantics.

## Important APIs/Data Structures
The central type is `struct elf_machine_handler`, a vtable containing machine names, table sizes, entry alignments, relocation section prefix, bitness, special-symbol arrays, and callbacks for relocation acceptance, symbol table output, section header output, relocation addend handling, relocation type mapping, relocation output, and ELF header output. `elf_machine_ssym` describes WRT special symbols such as GOT, PLT, and TLS forms. Flags include `ELF_SSYM_SYM_RELATIVE`, `ELF_SSYM_CURPOS_ADJUST`, and `ELF_SSYM_THREAD_LOCAL`.

## Control Flow
Generic ELF code selects an `elf_machine_handler` during object-format creation. Later output functions call through the handler whenever binary layout depends on machine class or ABI: symbol entries, section headers, relocation headers, relocation records, addend behavior, and ELF program header fields.

## Dependencies
The header depends on `elf.h` types such as `elf_symtab_entry`, `elf_secthead`, `elf_reloc_entry`, `elf_section_index`, and `elf_offset`. It also uses Yasm integer helpers through write macros for little-endian 32-bit and 64-bit integer emission.

## Integration Points
The x86, AMD64, and x32 implementation files each instantiate an `elf_machine_handler` using this contract. `elf.c` stores the active handler and exposes generic helper wrappers to `elf-objfmt.c`.

## Risks
The callbacks must agree with advertised sizes. If `write_reloc()` writes fewer or more bytes than `reloc_entry_size`, or `write_proghead()` writes a length different from `proghead_size`, object output becomes corrupt. The header assumes little-endian write helpers, matching the listed x86-family handlers.

## Test/Build Signals
Build coverage comes from compiling all ELF machine handlers against this vtable. Runtime test signals are ELF object byte comparisons for `elf32`, `elf64`, and `elfx32`, especially relocation-heavy cases.
