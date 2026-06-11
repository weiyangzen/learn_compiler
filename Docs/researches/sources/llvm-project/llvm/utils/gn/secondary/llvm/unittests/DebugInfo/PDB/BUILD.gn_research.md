# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/DebugInfo/PDB/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/DebugInfo/PDB/BUILD.gn`
Builds `DebugInfoPDBTests` with CodeView/MSF/PDB plus testing support, and also writes `llvm.srcdir.txt` next to the executable. Role is PDB-specific tests that depend on input-file directory discovery. Risk/study: same runtime-path fragility called out in comments for LogicalView.
