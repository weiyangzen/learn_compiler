# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCCodeEmitter.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchMCCodeEmitter.cpp`
- Purpose: encodes LoongArch `MCInst` into bytes and emits associated fixups/relaxation metadata.
- Important symbols: `encodeInstruction`, `getBinaryCodeForInstr`, `getMachineOpValue`, `getExprOpValue`, `expandToVectorLDI`, `expandAddTPRel`, helper `addFixup`.
- Dependencies: generated emitter include, LoongArch fixup kinds, `LoongArchMCExpr`, ELF relocation constants, subtarget feature `FeatureRelax`.
- Integration role: core binary encoder for assembler/object emission; lowers pseudo MC instructions (`PseudoVREPLI_*`, `PseudoAddTPRel_*`) into real encodings and attaches relocations.
- Risks: expression handling is strict and assertion-heavy; many relocation specifiers bypass target fixup enums and use literal relocation kinds directly. Relaxation correctness depends on `RelaxHint` plus feature gating.
