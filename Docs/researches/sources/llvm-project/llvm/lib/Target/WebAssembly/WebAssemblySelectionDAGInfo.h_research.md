# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySelectionDAGInfo.h

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySelectionDAGInfo.h`
- Purpose: declares `WebAssemblySelectionDAGInfo` and the small `WebAssemblyISD::NodeType` enum extension.
- Important symbols/config: enum values `CALL`, `RET_CALL`; overrides for target-node naming and memcpy/memmove/memset DAG emission hooks.
- Dependencies/integration: ties generated SDNode info to target-specific SelectionDAG lowering.
- Risks/study notes: small surface area, but it defines the target-node namespace boundary that the `.cpp` and generated code must agree on.
