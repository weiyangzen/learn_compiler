# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcSelectionDAGInfo.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSelectionDAGInfo.h`
Purpose: declares the SPARC-specific `SelectionDAGTargetInfo` wrapper.

Important symbols/configuration: includes generated SDNode enum definitions via `GET_SDNODE_ENUM`; exposes only constructor/destructor.

Dependencies/integration: referenced by `SparcSubtarget` as `TSInfo`. Generated enums must stay synchronized with TableGen node definitions.

Risks: none locally; semantic drift would come from generated node definitions, not this header.

Study notes: mostly a generated-enum anchor.
