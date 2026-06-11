# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareGlobals.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPrepareGlobals.cpp`
- Purpose: module pass for global-level SPIR-V cleanup, mainly replacing supported aliases with aliasees and assigning stable specialization constant IDs for AMD feature predicates.
- Important symbols: `tryReplaceAliasWithAliasee`, `tryAssignPredicateSpecConstIDs`, `SPIRVPrepareGlobalsImpl::runOnModule`.
- Dependencies: LLVM `GlobalAlias`, `CallInst`, module triple inspection, SPIR-V intrinsic `spv_named_boolean_spec_constant`, and string helpers.
- Integration role: normalizes module globals before deeper lowering. For AMD triples it also synthesizes a global string `llvm.amdgcn.feature.predicate.ids` encoding predicate-to-ID mappings for consumption later.
- Risks: alias replacement is deliberately conservative, skipping interposable aliases or aliasees. AMD predicate IDs are only assigned when placeholder ID is `UINT32_MAX`, so frontend/backend contract matters.
- Study notes: this pass is narrowly scoped but ABI-relevant because specialization constant IDs and alias materialization affect externally visible SPIR-V symbols.
