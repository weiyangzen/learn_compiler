# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/source-names-1.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/source-names-1.yaml`
- Purpose: DBI fixture for module source-file name extraction.
- Important symbols/config: module/object both `C:\src\test.obj`; `SourceFiles` contains `C:\src\test.c`.
- Dependencies/integration: likely paired diff against `source-names-2.yaml`.
- Risks/study notes: single-source-file case isolates filename reporting from multi-file ordering issues.
