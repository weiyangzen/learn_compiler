# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSelectionDAGInfo.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSelectionDAGInfo.h`
Purpose: declaration of the LoongArch `SelectionDAGTargetInfo` wrapper.
Important symbols/configuration: exposes generated SDNode enum include and a trivial subclass `LoongArchSelectionDAGInfo`.
Dependencies: LLVM `SelectionDAGTargetInfo` and generated `LoongArchGenSDNodeInfo.inc`.
Integration role: lets `LoongArchSubtarget` own and return target DAG metadata through a stable interface.
Risks: none beyond generated-data consistency.
Study notes: useful mainly as the type anchor connecting subtarget setup to generated DAG metadata.
