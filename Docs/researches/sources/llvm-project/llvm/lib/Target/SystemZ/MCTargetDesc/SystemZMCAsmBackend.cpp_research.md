# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCAsmBackend.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCAsmBackend.cpp`
Purpose: assembler backend for applying fixups, range-checking immediates/PC-relative relocations, and choosing ELF vs GOFF object writers. Important symbols: `extractBitsForFixup` centralizes SystemZ fixup semantics, including doubled PC-relative offsets and split-field `S20Imm`; `applyFixup` inserts big-endian bytes after `maybeAddReloc`; `writeNopData` emits byte `0x07`; `createSystemZMCAsmBackend` switches on `STI.getTargetTriple().isOSzOS()`. Dependencies/integration: uses `SystemZMCFixups.h`, ELF relocation definitions, `MCObjectTargetWriter`, and the MC backend registration path from `SystemZMCTargetDesc.cpp`. Risks/study notes: the code assumes exact target bit layouts from `MCFixupKindInfos`; `applyFixup` writes at `Data[I]` rather than `Data[Fixup.getOffset()+I]`, so correctness depends on the passed slice semantics of upstream MC code.
