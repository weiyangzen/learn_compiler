# Research: sources/llvm-project/llvm/lib/Target/VE/VECustomDAG.cpp

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VECustomDAG.cpp`
Purpose: implementation of VE vector/VVP SelectionDAG helper logic, especially packed-vs-normal vector handling, AVL/mask metadata, vector memory/reduction helpers, and DAG construction utilities.

Important symbols/configuration:
- Type helpers: `isPackedVectorType`, `splitVectorType`, `getLegalVectorType`, `getTypePacking`, `isMaskType`.
- Opcode classification/mapping: `getVVPOpcode`, `supportsPackedMode`, `isPackingSupportOpcode`, `isVVPOrVEC`, `isVVPUnaryOp`, `isVVPBinaryOp`, `isVVPReductionOp`.
- AVL/mask plumbing: `getAVLPos`, `getMaskPos`, `isLegalAVL`, `getNodeAVL`, `getNodeMask`, `getAnnotatedNodeAVL`.
- Node-property extractors: `getNodeChain`, `getMemoryPtr`, `getIdiomaticVectorType`, `getLoadStoreStride`, `getGatherScatterIndex/Scale`, `getStoredValue`, `getNodePassthru`.
- `VECustomDAG` methods build/legalize broadcasts, constant masks, packing/unpacking, split masks/strides/addresses, and reduction nodes.

Dependencies/integration:
- Depends on `VECustomDAG.h`, `VESelectionDAGInfo.h`, VEISD/VVP opcode sets from `VVPNodes.def`, and `SelectionDAG` APIs.
- Central utility layer for `VEISelLowering` vector legalization and packed-mode lowering.

Risks/study notes:
- Packed-mode legalization depends on the invariant that legal AVLs are wrapped in `VEISD::LEGALAVL`; violating that breaks later assumptions.
- Several helpers silently return empty `SDValue`/`nullopt`, so callers must branch carefully.
- Mask reductions are explicitly unimplemented in `getLegalReductionOpVVP` (`assert(!IsMaskReduction)`).
