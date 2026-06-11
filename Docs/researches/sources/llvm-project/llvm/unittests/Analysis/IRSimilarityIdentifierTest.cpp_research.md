# Research: sources/llvm-project/llvm/unittests/Analysis/IRSimilarityIdentifierTest.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/IRSimilarityIdentifierTest.cpp`
Purpose: exhaustive unit coverage for `IRSimilarityIdentifier`, `IRInstructionMapper`, and `IRSimilarityCandidate`, using inline LLVM IR snippets to validate instruction canonicalization, legality filtering, structural matching, and end-to-end similarity discovery.

Important symbols/configuration:
- `makeLLVMModule`, `getVectors`, `getSimilarities`: test helpers for IR parsing, mapper output extraction, and similarity search.
- `IRInstructionMapper` is exercised across opcode/type/predicate/call/memory-op dimensions.
- `Mapper.InstClassifier` toggles behavior for branches, indirect calls, and intrinsics.
- `longSimCandCompare` builds `IRSimilarityCandidate` ranges and checks either `isSimilar` or `compareStructure`.

Dependencies:
- `llvm/Analysis/IRSimilarityIdentifier.h` is the core API under test.
- `parseAssemblyString`, `LLVMContext`, `Module` provide synthetic IR input.
- `SpecificBumpPtrAllocator<IRInstructionData>` and `IRInstructionDataList` matter because mapper lifetime/storage is allocator-backed.
- `gtest` drives assertions.

Integration role:
- Encodes the contract for how LLVM IR is reduced into unsigned signatures and later grouped into structurally similar regions.
- Covers edge cases relevant to IR outlining/similarity consumers: commutativity, predicate isomorphism, debug records, PHIs/branches, intrinsics, EH ops, varargs, and call matching by name/signature.

Risks:
- Heavily value-by-position based (`UnsignedVec[i]`, fixed candidate start indices), so internal mapper ordering changes can break many tests.
- Large surface area makes this file a de facto spec; behavior changes in legality policy or canonicalization must update many expectations.
- Some comments are slightly imprecise (“same volatile settings are mapped to different unsigned integers” while asserting equality), so assertions are more reliable than prose.

Study notes:
- Legal instructions appear to get compact comparable IDs; illegal instructions are assigned large descending IDs above `Mapper.IllegalInstrNumber`.
- Similarity is tested in two layers: instruction-level equivalence and structure-level operand/cfg relation matching.
- Branch/PHI structure tests are especially useful for understanding region-relative control-flow matching rules.
