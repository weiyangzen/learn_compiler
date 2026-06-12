# Research: sources/yasm/modules/objfmts/elf/elf.c

## Purpose
This file provides the architecture-neutral ELF helper layer used by `elf-objfmt.c`. It manages active machine selection, special WRT symbols, relocation entries, string tables, symbol tables, section headers, relocation-section output, and ELF header dispatch.

## Important APIs/Data Structures
Exported APIs include `elf_set_arch()`, `elf_get_special_sym()`, relocation helpers, string table helpers, symbol table helpers, section header helpers, and program header helpers. The active machine is held in the file-static `elf_march`; special symbols are stored in `elf_ssyms`. The major structures are `elf_reloc_entry`, `elf_strtab_entry`, `elf_symtab_entry`, and `elf_secthead`, all declared in `elf.h`.

## Control Flow
Creation selects a machine handler and defines special symbols in the Yasm symbol table. Output code builds string tables and symbol tables by appending entries, assigns symbol indices with locals first, emits section bytes and relocations, then writes section and program headers through the selected machine handler. Relocation output maps symbols to ELF symbol indices, asks the handler for relocation type, and writes fixed-size relocation records.

## Dependencies
This file depends on `util.h`, `libyasm.h`, `elf.h`, and `elf-machine.h`. It directly references the three listed machine handlers: x86, AMD64, and x32.

## Integration Points
`elf-objfmt.c` uses this file for nearly every ELF-specific operation below the object-format layer. The machine handler files supply serialization callbacks. Associated-data callbacks attach ELF section headers to Yasm sections and ELF symbol entries to Yasm symbols.

## Risks
`elf_march` and `elf_ssyms` are file-static global state, so correctness assumes one active ELF machine context at a time. Special symbols are defined with NULL bytecodes, which comments identify as fragile. Section alignment requires powers of two. Symbol-size and EQU expressions must simplify to integers at output time or errors are propagated.

## Test/Build Signals
The file is built into all ELF object-format variants. Tests that compare object bytes validate string-table indices, local/global symbol ordering, section-header offsets, relocation records, and ELF header lengths.
