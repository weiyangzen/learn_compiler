# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/source-names-2.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/source-names-2.yaml`
- Purpose: alternate DBI source-name fixture differing only by source extension.
- Important symbols/config: same module/object path as file 1, but `SourceFiles` contains `C:\src\test.cc`.
- Dependencies/integration: tests that source file enumeration reflects the embedded list, not inferred object basename.
- Risks/study notes: `.c` vs `.cc` makes this a good regression pair for caching or dedup keyed too coarsely.
