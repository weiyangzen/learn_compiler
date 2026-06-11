# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSelectionDAGInfo.h

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSelectionDAGInfo.h`
- Purpose: declares custom MIPS SelectionDAG node opcodes and the `MipsSelectionDAGInfo` wrapper class.
- Important symbols/config: `MipsISD::NodeType` extends generated opcodes with `FAbs`, `DynAlloc`, `DOUBLE_SELECT_I`, and `DOUBLE_SELECT_I64`; class overrides `getTargetNodeName` and `verifyTargetNode`.
- Dependencies/integration: includes `SelectionDAGTargetInfo.h` plus generated `MipsGenSDNodeInfo.inc`; consumed by DAG lowering and verification paths.
- Risks/study notes: custom nodes here must stay synchronized with instruction selection/lowering code elsewhere; this file is the authoritative enum location for the manual cases in the `.cpp`.
