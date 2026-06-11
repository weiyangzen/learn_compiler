# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/llvm-ir2vec.cpp

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/llvm-ir2vec.cpp`
Purpose: the main CLI for triplet generation, entity dumping, and embedding generation for both LLVM IR and MIR. Important pieces are option/subcommand declarations, `ir2vec::processModule`, MIR `setupMIRContext` / `processWithVocabulary` helpers, and `main`; it depends on both helper libraries plus LLVM IR/MIR parsers and codegen target initialization. Integration role: dispatch layer that chooses IR vs MIR mode and subcommand behavior; key risks are a likely logic bug where IR-mode non-embedding paths call `writeTripletsToStream` even for the `entities` subcommand inside `processModule`, and several MIR setup paths call `exit(1)` instead of returning structured errors.
