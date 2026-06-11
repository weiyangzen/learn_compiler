# Research: sources/llvm-project/llvm/unittests/IR/VPIntrinsicTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/IR/VPIntrinsicTest.cpp`
- Purpose: validates the VP intrinsic registry and API surface, including declaration synthesis, opcode/intrinsic round-trips, mask/VL parameter positions, reducibility classification, and `canIgnoreVectorLengthParam`.
- Important symbols/configuration: `createVPDeclarationModule()` manufactures a synthetic module declaring a broad VP intrinsic corpus across arithmetic, reductions, memory ops, conversions, compares, and experimental intrinsics. Macro-driven tests over `llvm/IR/VPIntrinsics.def` check scope pairing and registration completeness.
- Dependencies/integration/risk/study notes: exercises `VPIntrinsic`, `VPReductionIntrinsic`, `Intrinsic::ID`, `ISD::NodeType`, and assembler parsing. It ties tablegen/`.def` metadata to runtime query APIs; any new VP intrinsic, changed signature, or mask/VL convention must update this synthetic module or the round-trip assertions.
