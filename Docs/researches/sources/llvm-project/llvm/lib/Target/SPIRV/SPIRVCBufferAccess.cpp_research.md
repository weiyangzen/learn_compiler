# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCBufferAccess.cpp

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCBufferAccess.cpp`
- Purpose: module pass that rewrites HLSL constant-buffer member globals into SPIR-V resource-member pointers using `llvm.spv.resource.getpointer`.
- Important symbols/configuration:
  - `findHandleDef(GlobalVariable *)` scans handle global users for the store that defines the resource handle.
  - `replaceCBufferAccesses(Module &)` performs the whole transform:
    - reads `!hlsl.cbs` via `hlsl::CBufferMetadata::get`,
    - converts constant users to instructions with `convertUsersOfConstantsToInstructions`,
    - derives cbuffer layout from the handle’s `TargetExtType` parameter,
    - computes member index via `StructLayout::getElementContainingOffset`,
    - inserts `Intrinsic::spv_resource_getpointer`,
    - replaces member-global uses, then erases member globals, handle stores, handle globals, and metadata.
- Dependencies: `SPIRV.h`, HLSL cbuffer metadata support, SPIR-V intrinsics, `IRBuilder`, `ReplaceConstant`. The padding-type predicate keys on `TargetExtType` name `"spirv.Padding"`.
- Integration role: canonicalizes cbuffer access before later SPIR-V lowering passes so downstream GEP folding can emit a single `OpAccessChain`.
- Risks:
  - `findHandleDef` only recognizes handle defs stored into the handle global; alternative producer shapes are fatal.
  - Member mapping uses byte offset to pick a containing struct element, so correctness depends on frontend metadata matching LLVM layout exactly.
  - The pass deletes original globals/metadata eagerly after replacement.
- Study notes: the pass is narrow and metadata-driven; understanding `hlsl::CBufferMetadata` shape is the next step if behavior looks odd.
