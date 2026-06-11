# Research: sources/llvm-project/llvm/lib/Target/VE/VVPISelLowering.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VVPISelLowering.cpp`
- Purpose: lowers generic/VP vector DAG nodes into VE’s intermediate `VVP_*` nodes and legalizes packed-vector and AVL semantics.
- Important symbols/configuration: `lowerToVVP` maps generic or VP ops to VEISD VVP opcodes, synthesizing default mask/AVL when absent; `lowerVVP_LOAD_STORE` and `lowerVVP_GATHER_SCATTER` build explicit mask/AVL/pointer-stride forms; `splitVectorOp`, `splitPackedLoadStore`, and `legalizePackedAVL` handle dense packed vectors (`v512*`) by splitting into 256-lane halves or annotating AVL via `LEGALAVL`.
- Dependencies/integration: depends on `VECustomDAG`, `VESelectionDAGInfo`, and numerous helper queries from `VETargetLowering` such as `getVVPOpcode`, `getIdiomaticVectorType`, `getTypePacking`, `supportsPackedMode`, `getAnnotatedNodeAVL`.
- Risks/study notes: many code paths assume mask/AVL conventions are already normalized; several TODOs remain, including lower-AVL inference from mask and odd/even splitting; packed-mode legalization is central to understanding why TableGen exposes both 256-lane and 512-lane instruction families.
