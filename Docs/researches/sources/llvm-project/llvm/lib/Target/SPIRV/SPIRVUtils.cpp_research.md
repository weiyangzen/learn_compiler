# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVUtils.cpp

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVUtils.cpp`
Purpose: large utility implementation file covering metadata recovery, string/immediate encoding, decoration/instruction builders, address-space and memory mapping, builtin-name handling, CFG ordering, type/register helpers, and several lowering-specific helpers.

Important symbols/configuration: metadata recovery comes from `extractFunctionTypeFromMetadata`, `extractAsmConstraintsFromMetadata`, `getOriginalFunctionType`, and `getOriginalAsmConstraints`, keyed off named metadata like `spv.cloned_funcs` and `spv.mutated_callsites`. Emission helpers include `addStringImm`, `addNumImm`, `buildOpName`, `buildOpDecorate`, `buildOpMemberDecorate`, and `buildOpSpirvDecorations`; the latter explicitly ignores FP-related decoration metadata (`NoContraction`, `FPFastMathMode`). Lowering helpers include `addressSpaceToStorageClass`, `getMemSemantics*`, `getMemScope`, `setRegClassType`, `createVirtualRegister`, `createContinuedInstructions`, `getSpirvLoopControlOperandsFromLoopMetadata`, `reconstitutePeeledArrayType`, `getSpirvLinkageTypeFor`, and `getOrCreateBackendServiceFunction`.

Dependencies/integration role: this file touches nearly every backend layer: LLVM IR metadata and intrinsics, GlobalISel MIR builders, SPIR-V opcode/enum tables, subtarget feature checks, demangling, dominator/loop analysis, and SPIR-V global type/registry services. `PartialOrderingVisitor` and `sortBlocks()` are especially important for SPIR-V CFG/order requirements; other helpers encode the backend’s hard-coded mappings between LLVM constructs and SPIR-V storage classes, memory semantics, and builtins.

Risks/study notes: many helpers assume exact metadata or MIR shapes and call `report_fatal_error`/`assert` on mismatch, so malformed IR is expected to fail fast rather than degrade. Several tables are stringly-typed and hand-maintained: builtin name recognition, sync-scope names, address-space mappings, and linkage policy are all easy drift points. The reducible-graph assumption in `PartialOrderingVisitor` is explicit and central; if structurization/order logic fails, start there.
