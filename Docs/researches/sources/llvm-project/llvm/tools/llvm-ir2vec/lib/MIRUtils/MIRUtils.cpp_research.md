# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/MIRUtils/MIRUtils.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/MIRUtils/MIRUtils.cpp`
Purpose: implementation of MIR vocabulary initialization, triplet generation, entity mapping, and embedding streaming. Important symbols are `initializeVocabulary`, `initializeVocabularyForLayout`, `generateTriplets`, and `writeEmbeddingsToStream`; dependencies are `llvm/CodeGen/MIR2Vec.h`, `MachineModuleInfo`, `MachineFunction`, and target instruction/register info. Integration role: MIR-mode backend for CLI subcommands; risks are boolean error signaling instead of `Error`, `writeEmbeddingsToStream` hard-coding `MIR2VecKind::Symbolic`, and layout-only vocabulary initialization depending on the first available machine function.
