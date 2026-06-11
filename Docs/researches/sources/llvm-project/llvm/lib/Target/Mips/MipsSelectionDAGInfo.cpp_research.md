# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSelectionDAGInfo.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSelectionDAGInfo.cpp`
- Purpose: implements MIPS-specific `SelectionDAGTargetInfo` hooks.
- Important symbols/config: constructor passes generated node metadata `MipsGenSDNodeInfo`; `getTargetNodeName` manually names a few custom nodes (`FAbs`, `DynAlloc`, `DOUBLE_SELECT_I`, `DOUBLE_SELECT_I64`) that are not yet described in `.td`; `verifyTargetNode` exempts `MipsISD::ERet` from generic operand-count verification.
- Dependencies/integration: depends on generated `MipsGenSDNodeInfo.inc` and `MipsISD::NodeType` declarations from the header; used by `MipsSubtarget` via `TSInfo`.
- Risks/study notes: manual switch cases are easy to drift from generated node definitions; the `ERet` bypass is a targeted workaround and should be treated as backend debt.
