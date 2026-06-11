# Research: sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/export.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/export.yaml`
Purpose: WholeProgramDevirt export summary fixture with several virtual call result categories. Important schema: a live `GlobalValueMap` node records `TypeTestAssumeVCalls`, `TypeCheckedLoadVCalls`, `TypeTestAssumeConstVCalls`, and `TypeCheckedLoadConstVCalls`, each carrying GUIDs/offsets or `VFunc`+`Args`. Integration: exercises export-side encoding of devirtualization opportunities, including const-prop argument tuples. Risks/study notes: compact but high-value for understanding the summary format.
