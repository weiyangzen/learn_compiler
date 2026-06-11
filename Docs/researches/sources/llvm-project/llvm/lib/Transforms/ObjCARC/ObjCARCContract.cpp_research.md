# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCContract.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCContract.cpp`
- Purpose: late ARC contraction pass that fuses low-level ARC call patterns into stronger runtime forms and redoes return-value optimizations.
- Important symbols/config: `ObjCARCContract` drives peepholes such as `retain -> retainRV`, `retain+autorelease -> fused retainAutorelease`, release/load/store/retain -> `objc_storeStrong`, and attached-call bundle handling; `UseObjCClaimRV` and `useClaimRuntimeCall` gate claim-RV generation by target/OS.
- Dependencies/integration: relies heavily on `DependencyAnalysis`, `ProvenanceAnalysis`, AA, dominator tree, EH funclet colors, and `BundledRetainClaimRVs`; exposed as both legacy and new PM pass.
- Risks/study notes: correctness hinges on strict adjacency/dominance and ARC semantic assumptions; store-strong contraction is single-basic-block and alias-analysis sensitive; CFG may change due to critical-edge splitting for invokes.
