# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCTargetDesc.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/SparcMCTargetDesc.cpp`
- Purpose: registers all SPARC MC-layer components and instantiates generated searchable tables, register info, instr info, and subtarget info.
- Important symbols: searchable-table namespaces `SparcASITag`/`SparcPrefetchTag`, `createSparcMCAsmInfo`, `createSparcV9MCAsmInfo`, `createSparcMCInstrInfo`, `createSparcMCRegisterInfo`, `createSparcMCSubtargetInfo`, and `LLVMInitializeSparcTargetMC`.
- Dependencies/integration: central MC registration point for asm info, code emitter, asm backend, target streamers, subtarget info, register info, and instruction printer across `sparc`, `sparcv9`, and `sparcel`.
- Risks: `createSparcMCSubtargetInfo` forces `Feature64Bit` on 64-bit triples even if the requested CPU feature set omitted it; V9 CFA setup differs from 32-bit by a fixed 2047 stack bias.
- Study notes: if MC-layer behavior seems missing, this is the file that decides whether the target component is even registered.
