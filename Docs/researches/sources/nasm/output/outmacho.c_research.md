# Research: sources/nasm/output/outmacho.c

## Purpose
`outmacho.c` implements NASM Mach-O object output for i386 and x86-64 Darwin/MacOS targets. It builds Mach-O headers, segment and section commands, relocations, symbol/string tables, format pragmas, and DWARF debug sections.

## Important APIs/Data Structures
The exported format descriptors are `of_macho32` and `of_macho64`. Important callbacks include `macho32_init()`, `macho64_init()`, `macho_output()`, `macho_symdef()`, `macho_section()`, `macho_herelabel()`, `macho_sectalign()`, `macho_cleanup()`, and the `macho_pragma_list`. Core structures include `macho_fmt`, `section`, `reloc`, `symbol`, debug file/dir/section lists, and the known-section/attribute tables.

## Control Flow
Initialization selects a 32-bit or 64-bit `macho_fmt`, creates special symbols such as `..tlvp` and 64-bit `..gotpcrel`, and resets section/symbol tables. Section parsing maps traditional names like `.text` and `.debug_line` to Mach-O segment/section pairs, validates explicit `segment,section` names, applies attributes, and stores sections by name and NASM index. Output writes bytes to SAA buffers, grows zerofill sections, classifies absolute/relative/TLV/GOT/branch relocations, and rejects unsupported section-base or `WRT` forms. Finalization lays out symbols, calculates sizes, fixes relocation symbol numbers, writes headers/commands/data/relocs/symbols/strings, and frees all state.

## Dependencies
The file depends on NASM core output, labels, diagnostics, SAA/RAA storage, red-black trees, hash tables, `outlib.h`, version/signature helpers, `dwarf.h`, and `macho.h`. It uses Mach-O constants such as load command IDs, section attributes, relocation kinds, platform IDs, CPU types, and `MH_SUBSECTIONS_VIA_SYMBOLS`.

## Integration Points
`of_macho32` and `of_macho64` connect the assembler frontend to the backend and expose DWARF debug formats. Pragmas handle `subsections_via_symbols`, `no_dead_strip`, and `build_version`; the first affects label/subsection behavior and disables jump-match optimization. Debug line callbacks collect source positions during code emission and synthesize `.debug_abbrev`, `.debug_info`, `.debug_line`, and `.debug_str` Mach-O sections during cleanup.

## Risks
Relocation classification is architecture- and opcode-sensitive, including instruction-byte peeks for branch and GOT-load relocations. Mach-O 64-bit forbids some 32-bit absolute address forms. Section names are fixed-length fields, so validation and truncation behavior matter. Debug generation assumes line/file state has been initialized and writes compact DWARF v2-like data directly. Build-version parsing must match accepted platform and version syntax.

## Test/Build Signals
Build coverage requires `OF_MACHO32` and/or `OF_MACHO64`. Runtime signals include valid `-f macho32` and `-f macho64` objects, correct `.text`/`.data`/`.bss`/DWARF section mapping, expected relocations for absolute, PC-relative, branch, TLV, GOT, and GOT-load cases, sorted local/defined/undefined symbol tables, honored pragmas, and readable DWARF line info in generated objects.
