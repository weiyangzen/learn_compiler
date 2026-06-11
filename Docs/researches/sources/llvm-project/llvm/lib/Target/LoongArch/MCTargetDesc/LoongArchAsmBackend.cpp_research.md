# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchAsmBackend.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchAsmBackend.cpp`
Purpose: implements the MC assembler backend: fixup kind lookup, fixup encoding, relocation emission, linker-relaxation handling, DWARF relaxation, and nop emission.
Important symbols/configuration: `getFixupKind` maps textual reloc names to ELF fixup kinds; `getFixupKindInfo` defines target fixup bit layouts; `adjustFixupValue` encodes branches and hi/lo pieces; `addReloc` handles ordinary relocations, relax relocations, and add/sub relocation pairs; `relaxAlign`, `relaxLEB128`, `relaxDwarfLineAddr`, and `relaxDwarfCFA` synthesize relocatable debug/alignment fragments.
Dependencies: ELF relocation constants, `LoongArchFixupKinds.h`, `MCAssembler`/`MCObjectWriter`, section/linker-relaxation state, DWARF opcodes, endian helpers.
Integration role: this is the object-emission authority for how LoongArch fixups become bytes and relocations, especially when linker relaxation or symbolic differences are involved.
Risks: relocation/fixup logic is subtle and high impact. PC-relative resolution and linker-relaxable section handling are complex; mistakes here become object-format or linker bugs, not just codegen misselection. `writeNopData` assumes 4-byte nop granularity.
Study notes: compare `lowerSymbolOperand` in `LoongArchMCInstLower.cpp` with `addReloc` here to understand the full machine-operand-to-relocation path.
