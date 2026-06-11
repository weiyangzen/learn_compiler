# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSelectionDAGInfo.cpp

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSelectionDAGInfo.cpp`
- Purpose: PPC-specific `SelectionDAGTargetInfo` implementation for target node naming, selective node verification, and libc-style DAG helper lowering hooks.
- Important symbols/config: constructor passes generated node metadata `PPCGenSDNodeInfo`; `getTargetNodeName` only names a small subset of `PPCISD` opcodes; `verifyTargetNode` suppresses generic verification for known PPC multi-result/type-special nodes; `EmitTargetCodeFor*` mostly forwards to `SelectionDAG` helpers.
- Dependencies/integration: depends on `PPCGenSDNodeInfo.inc`, `PPCISD::NodeType`, and generic `SelectionDAG` helper APIs; instantiated by `PPCSubtarget`.
- Risks/study notes: verification exceptions are narrow and hard-coded, so adding new custom nodes may require updating this file; `EmitTargetCodeForStrcpy` special-cases `stpcpy` by delegating to the base target hook; there is a harmless stray extra `;` after `getMemccpy` return.
