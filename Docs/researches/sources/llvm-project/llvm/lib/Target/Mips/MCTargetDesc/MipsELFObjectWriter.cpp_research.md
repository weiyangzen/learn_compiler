# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFObjectWriter.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsELFObjectWriter.cpp`
- Implements the MIPS ELF object writer, especially relocation type selection, relocation ordering, and “relocate with symbol vs section” policy.
- `getRelocType()` maps `MCFixup` kinds and `MCValue` specifiers to ELF relocation numbers, including compound relocations for 64-bit forms and TLS symbol typing (`STT_TLS`).
- `sortRelocs()` encodes a MIPS-specific ABI rule: on REL-style ABIs, HI16/GOT16-style relocations must be ordered near matching LO16 relocations so linkers can reconstruct split addends. The code stable-sorts by offset, then reorders via a list and matching heuristic.
- `needsRelocateWithSymbol()` is the section-vs-symbol decision table. It includes special handling for `STO_MIPS_MICROMIPS`, paired HI/LO relocations, and many conservative `true` returns for under-confirmed cases.
- Integration role: this is the ELF relocation semantics center for MIPS object emission.
- Risks: relocation matching rules are subtle and ABI historical rather than purely spec-driven; wrong ordering or symbol/section decisions produce linker-only failures. The file explicitly notes unsupported MIPS16 relocation paths.
- Study note: `getMatchingLoType()` and `sortRelocs()` are key for understanding why MIPS relocation streams are not just offset-sorted.
