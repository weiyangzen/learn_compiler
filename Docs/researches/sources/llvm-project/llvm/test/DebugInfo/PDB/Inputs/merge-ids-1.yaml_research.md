# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-1.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/merge-ids-1.yaml`
- Purpose: first half of an IPI merge fixture for string/id deduplication.
- Important symbols/config: `LF_STRING_ID` records for `One`, `Two`, `OnlyInFirst`, `SubOne`, `SubTwo`; `LF_SUBSTR_LIST` combines `SubOne`/`SubTwo`; final `LF_STRING_ID` `Main` references the substring list via `Id: 4101`.
- Dependencies/integration: pure `IpiStream` input, so behavior under test is ID graph merging, not TPI merging.
- Risks/study notes: ordering is topological and index-sensitive; `Main` depends on canonicalization of both child string IDs and the `LF_SUBSTR_LIST`.
