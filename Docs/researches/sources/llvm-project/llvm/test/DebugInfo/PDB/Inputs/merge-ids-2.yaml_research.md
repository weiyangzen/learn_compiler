# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-2.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-2.yaml`
- Purpose: second half of the IPI merge fixture, reordering shared IDs and adding `OnlyInSecond`.
- Important symbols/config: shared atoms `SubTwo`, `SubOne`, `One`; unique atom `OnlyInSecond`; `LF_SUBSTR_LIST` uses reversed local indices `[4098, 4096]`; `Main` references that list via `Id: 4099`.
- Dependencies/integration: paired with `merge-ids-1.yaml` to verify order-independent merge of semantically identical ID graphs.
- Risks/study notes: the reversed emission order is the key stressor; a naïve merge keyed only by raw type index would fail.
