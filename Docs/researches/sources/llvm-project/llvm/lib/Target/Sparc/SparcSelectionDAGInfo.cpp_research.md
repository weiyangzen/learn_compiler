# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcSelectionDAGInfo.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSelectionDAGInfo.cpp`
Purpose: constructs SPARC-specific `SelectionDAGTargetInfo` using generated SDNode metadata.

Important symbols/configuration: includes `SparcGenSDNodeInfo.inc` and passes `SparcGenSDNodeInfo` into the base `SelectionDAGGenTargetInfo` constructor. Destructor is defaulted.

Dependencies/integration: paired with the header and used by `SparcSubtarget`. The generated SD node info corresponds to target DAG nodes declared in TableGen, especially in `SparcInstrInfo.td`.

Risks: very little handwritten logic; correctness is mostly generated-data integrity.

Study notes: this is the MC/codegen plumbing that lets generic SelectionDAG infrastructure know SPARC-specific node enums/descriptions.
