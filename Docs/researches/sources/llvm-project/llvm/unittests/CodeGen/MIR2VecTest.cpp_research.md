# Research: sources/llvm-project/llvm/unittests/CodeGen/MIR2VecTest.cpp

Source group: `group-007234-87311f7aa05b`
Grouped report: `Docs/researches/groups/group-007234-87311f7aa05b_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/MIR2VecTest.cpp`
- Purpose: tests MIR embedding vocabulary construction and symbolic embedding generation for `llvm/CodeGen/MIR2Vec.h`.
- Important symbols: `MIRVocabulary::extractBaseOpcodeName`, `MIRVocabulary::create`, `createDummyVocabForTest`, canonical index/key queries (`getCanonicalIndexForBaseName`, `getStringKey`, `getCanonicalSize`), `MIREmbedder::create`, `SymbolicMIREmbedder::create`, and per-IR-unit embedding APIs `getMInstVector`, `getMBBVector`, `getMFunctionVector`.
- Configuration/dependencies: real x86_64 `TargetMachine`, `TargetInstrInfo`, `TargetRegisterInfo`, and `MachineFunction`; helper fixtures synthesize a vocabulary from simple `Embedding` maps and create real machine instructions by opcode name.
- Integration role: validates opcode canonicalization, deterministic vocab indexing, required non-empty vocab sections, handling of unknown opcodes, physical vs virtual register operand lookup, and reachability-sensitive function embedding.
- Risks: some expectations are target-specific and intentionally loose (`canonical size > 6880` for X86). Tests assume opcode names like `NOOP`, `RET64`, `MOV32rr`, and register-class names such as `GR32`.
- Study notes: the embedding math is additive and weight-scaled by global MIR2Vec weights (`OpcWeight`, `RegOperandWeight`, `CommonOperandWeight`). Function embeddings only include reachable blocks, which is explicitly exercised.
