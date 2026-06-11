# Research: sources/llvm-project/llvm/lib/Target/VE/VESelectionDAGInfo.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VESelectionDAGInfo.cpp`
- Purpose: implements VE-specific SelectionDAG target-info naming and verification hooks.
- Important symbols/configuration: constructor wires generated SDNode metadata via `VEGenSDNodeInfo`; `getTargetNodeName` names `VEISD::GLOBAL_BASE_REG` and `VEISD::LEGALAVL`; `verifyTargetNode` special-cases `VEISD::GETSTACKTOP`.
- Dependencies/integration: pairs with `VESelectionDAGInfo.h`; instantiated from `VESubtarget`.
- Risks/study notes: `GETSTACKTOP` bypasses generic verification because result typing differs from the generator’s expectation, which is a good indicator that VE carries nonstandard target nodes needing care in DAG debugging.
