# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSelectionDAGInfo.h

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSelectionDAGInfo.h`
- Declares `XtensaSelectionDAGInfo`, a thin subclass of `SelectionDAGGenTargetInfo`, and exposes generated SDNode enums through `GET_SDNODE_ENUM`.
- Its role is the public type boundary for Xtensa DAG metadata; risk is mostly maintenance drift if generated node enums/descriptors evolve but the subtarget continues to instantiate the generic base instead of this Xtensa-specific class.
