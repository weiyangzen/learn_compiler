# Research: sources/llvm-project/llvm/lib/Target/VE/VESelectionDAGInfo.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VESelectionDAGInfo.h`
- Purpose: declares VE-specific target DAG node namespace and DAG-info class.
- Important symbols/configuration: `VEISD::NodeType` adds `GLOBAL_BASE_REG` and `LEGALAVL` after generated opcodes; `LEGALAVL` documents VE’s distinction between raw VP EVL and VE-legal VL semantics in bytes/packed lanes.
- Dependencies/integration: used by DAG lowering/legalization code and target-node verification.
- Risks/study notes: the comment on `LEGALAVL` is important for understanding later VVP legalization code; this header only names a subset of VEISD nodes visible here.
