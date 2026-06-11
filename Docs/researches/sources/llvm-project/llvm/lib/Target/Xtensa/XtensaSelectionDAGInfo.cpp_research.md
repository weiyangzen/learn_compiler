# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSelectionDAGInfo.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSelectionDAGInfo.cpp`
- Minimal implementation file for Xtensa DAG target info; it pulls in generated SDNode descriptors via `GET_SDNODE_DESC` and constructs `SelectionDAGGenTargetInfo` with `XtensaGenSDNodeInfo`.
- Dependencies are the generated `XtensaGenSDNodeInfo.inc` and the matching header; study note: this file adds no Xtensa-specific behavior beyond wiring generated node metadata into the SelectionDAG layer.
