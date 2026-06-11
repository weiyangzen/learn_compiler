# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSelectionDAGInfo.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSelectionDAGInfo.cpp`
Purpose: instantiates target SelectionDAG node metadata using generated `LoongArchGenSDNodeInfo`.
Important symbols/configuration: `GET_SDNODE_DESC` include and constructor wiring into `SelectionDAGGenTargetInfo`.
Dependencies: generated SDNode info from TableGen.
Integration role: provides the target-specific `SelectionDAGTargetInfo` object later attached by the subtarget.
Risks: minimal hand-written logic; behavior depends almost entirely on generated data.
Study notes: this file is small because the interesting DAG node definitions live in `.td` sources such as `LoongArchLSXInstrInfo.td`.
