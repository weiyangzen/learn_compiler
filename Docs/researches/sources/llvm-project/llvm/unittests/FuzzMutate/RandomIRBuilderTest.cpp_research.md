# Research: sources/llvm-project/llvm/unittests/FuzzMutate/RandomIRBuilderTest.cpp

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/FuzzMutate/RandomIRBuilderTest.cpp`
- Purpose: tests `RandomIRBuilder` source/sink selection and helper creation routines under tricky IR constraints.
- Important symbols: `RandomIRBuilder`, `findOrCreateSource`, `newSource`, `connectToSink`, `createStackMemory`, `findOrCreateGlobalVariable`, plus descriptors like `shuffleVectorDescriptor`, `insertValueDescriptor`, `gepDescriptor`.
- Dependencies: FuzzMutate random/mutator APIs, LLVM IR parsing/verifier, dominator tree, and randomized loops seeded by `Seed = 5`.
- Integration role: validates that randomized IR construction respects LLVM legality rules: no invalid shuffle masks/sinks, no post-`invoke` unsafe insertions, no `swifterror` misuse, no switch-case corruption, no bad sinking into intrinsics or call operands, and correct domination between chosen sources and sinks.
- Risks: stochastic tests loop a bounded number of times, so they sample behavior rather than exhaustively prove it. They rely heavily on verifier success as the safety check.
- Study notes: several tests encode specific IR hazards the builder must avoid: unsized pointers for GEP, special intrinsic operands (`immarg`, token-like restrictions), orphan blocks, and forbidden addrspaces for AMDGCN-like contexts.
