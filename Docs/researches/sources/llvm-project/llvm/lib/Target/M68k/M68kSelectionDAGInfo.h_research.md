# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kSelectionDAGInfo.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSelectionDAGInfo.h`
Declares `M68kSelectionDAGInfo`, inheriting from `SelectionDAGGenTargetInfo` and exposing only construction/destruction plus `verifyTargetNode`. Its main role is to host generated SDNode enums and the verification override used by the subtarget. The narrow surface suggests most SelectionDAG semantics are in TableGen and lowering, not here.
